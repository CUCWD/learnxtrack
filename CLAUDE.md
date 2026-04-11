# CLAUDE.md — LearnXTrack

This file is read automatically by Claude Code on every session start.
Do not delete it. Update it as architecture decisions are made.

---

## What this repo is

**LearnXTrack** — Learner xAPI Package Manager and Experience Tracker.
A standalone Django IDA that uploads, versions, and serves xAPI content packages
(Unity3D WebGL, Articulate Storyline) to any LMS via LTI 1.3, then tracks
learner engagement via xAPI statements routed to an Open edX LRS (Ralph).

GitHub: https://github.com/CUCWD/learnxtrack
Scaffolded from: `cookiecutter-django-ida` (Open edX)

---

## Non-negotiable conventions

- **Port:** 8600 everywhere — Dockerfile EXPOSE, gunicorn bind, docker-compose ports
- **License:** Apache 2.0
- **Python:** 3.12
- **Django apps:** `lti`, `packages`, `xapi` — no other top-level apps
- **Naming:** LearnXTrack (brand), `learnxtrack` (Python/repo), `LearnXTrack.XApi` (Unity namespace)
- **UUIDs:** All model primary keys are UUIDs (`uuid.uuid4`, `editable=False`)
- **Timestamps:** All models have `created_at = auto_now_add`, `updated_at = auto_now`
- **Activity IRI:** Locked to `Package`, never `PackageVersion` — changing it breaks LRS history
- **No edX tracking logs:** LearnXTrack posts enriched xAPI directly to Ralph. Do NOT use ERB.

---

## Django app structure

```
learnxtrack/
├── lti/           # LTI 1.3 launch, platform registry, roster
├── packages/      # Package upload, versioning, S3 management
└── xapi/          # xAPI broker endpoint, statement enrichment
```

---

## Models — lti/models.py

### Platform
```python
id              = UUIDField(pk)
issuer          = URLField(unique=True)          # LTI iss claim
client_id       = CharField(max_length=255)
platform_name   = CharField(max_length=255)
platform_type   = CharField(choices=[openedx, canvas, blackboard, d2l, other])
auth_login_url  = URLField()
auth_token_url  = URLField()
key_set_url     = URLField()
deployment_ids  = JSONField(default=list)
nrps_supported  = BooleanField(default=True)
ags_supported   = BooleanField(default=True)
is_active       = BooleanField(default=True)
created_at      = DateTimeField(auto_now_add=True)
updated_at      = DateTimeField(auto_now=True)
```

### LTIContext
```python
id               = UUIDField(pk)
platform         = FK(Platform, CASCADE)
context_id       = CharField(max_length=255)     # raw LTI context.id, opaque
context_title    = CharField(max_length=512, blank=True)
context_label    = CharField(max_length=128, blank=True)
lms_course_url   = URLField(null=True, blank=True)   # Open edX only, nullable
nrps_endpoint    = URLField(null=True, blank=True)
roster_synced_at = DateTimeField(null=True, blank=True)
created_at       = DateTimeField(auto_now_add=True)
updated_at       = DateTimeField(auto_now=True)

Meta: unique_together = ("platform", "context_id")
```

### LTILaunchSession
```python
id                  = UUIDField(pk)              # becomes xAPI context.registration
context             = FK(LTIContext, CASCADE)
package_version     = FK("packages.PackageVersion", SET_NULL, null=True)
actor_account_name  = CharField(max_length=255)  # LMS user ID (sub claim)
actor_name          = CharField(max_length=255, blank=True)
actor_email         = EmailField(null=True, blank=True)
resource_link_id    = CharField(max_length=255)
deployment_id       = CharField(max_length=255, blank=True)
launched_at         = DateTimeField(auto_now_add=True)
```

### RosterMember
```python
id           = UUIDField(pk)
context      = FK(LTIContext, CASCADE)
lms_user_id  = CharField(max_length=255)
name         = CharField(max_length=255, blank=True)
email        = EmailField(null=True, blank=True)
role         = CharField(choices=[Learner, Instructor, Other])
status       = CharField(choices=[Active, Inactive])
synced_at    = DateTimeField(auto_now=True)

Meta: unique_together = ("context", "lms_user_id")
```

---

## Models — packages/models.py

### Package
```python
id               = UUIDField(pk)
slug             = SlugField(unique=True)         # kebab-case, permanent
display_name     = CharField(max_length=255)
description      = TextField(blank=True)
activity_iri     = URLField(unique=True)           # xAPI object.id — NEVER change after publish
content_type     = CharField(choices=[unity3d, storyline, other])
is_published     = BooleanField(default=False)
current_version  = FK("PackageVersion", SET_NULL, null=True, related_name="+")
created_by       = FK(settings.AUTH_USER_MODEL, SET_NULL, null=True)
created_at       = DateTimeField(auto_now_add=True)
updated_at       = DateTimeField(auto_now=True)
```

### PackageVersion
```python
id                = UUIDField(pk)
package           = FK(Package, CASCADE, related_name="versions")
version_number    = PositiveIntegerField()        # auto-incremented per package
s3_key            = CharField(max_length=1024)
s3_bucket         = CharField(max_length=255)
file_size_bytes   = BigIntegerField(default=0)
original_filename = CharField(max_length=512)
version_notes     = TextField(blank=True)
tincan_manifest   = JSONField(default=dict)       # parsed tincan.xml
is_current        = BooleanField(default=False)
uploaded_by       = FK(settings.AUTH_USER_MODEL, SET_NULL, null=True)
created_at        = DateTimeField(auto_now_add=True)

Meta: unique_together = ("package", "version_number")
```

---

## LTI 1.3 — PyLTI1p3

Three URL patterns required:

```python
path("lti/login/",                views.lti_login,  name="lti-login"),
path("lti/launch/",               views.lti_launch, name="lti-launch"),
path("lti/.well-known/jwks.json", views.jwks,       name="lti-jwks"),
```

`DjangoDbToolConf` (custom class) bridges PyLTI1p3's `ToolConfAbstract`
to the `Platform` model — `find_registration_by_issuer_and_client_id()`
and `find_deployment()` both query the DB.

Settings needed:
```python
LTI_TOOL_PRIVATE_KEY = env("LEARNXTRACK_LTI_PRIVATE_KEY")   # PEM
LTI_TOOL_PUBLIC_KEY  = env("LEARNXTRACK_LTI_PUBLIC_KEY")    # PEM
CLOUDFRONT_SIGNED_URL_TTL = 3600
XAPI_BROKER_ENDPOINT = env("LEARNXTRACK_XAPI_BROKER_ENDPOINT")
RALPH_LRS_ENDPOINT   = env("LEARNXTRACK_RALPH_LRS_ENDPOINT")
RALPH_LRS_USERNAME   = env("LEARNXTRACK_RALPH_LRS_USERNAME")
RALPH_LRS_PASSWORD   = env("LEARNXTRACK_RALPH_LRS_PASSWORD")
AWS_S3_BUCKET        = env("LEARNXTRACK_S3_BUCKET")
AWS_CLOUDFRONT_DOMAIN = env("LEARNXTRACK_CLOUDFRONT_DOMAIN")
```

---

## xAPI broker — /xapi/statements/

POST endpoint in `xapi/views.py`. Flow:

1. Validate `Authorization: Bearer <xapi_token>` (Django signing, salt="xapi-broker")
2. Look up `LTILaunchSession` by `context.registration` UUID in request body
3. Enrich statement with context extensions:
   - `https://learnxtrack.example.com/extensions/package-version`
   - `https://learnxtrack.example.com/extensions/lti-context-id`
   - `https://learnxtrack.example.com/extensions/platform-issuer`
   - `https://learnxtrack.example.com/extensions/scene-id` (if present)
4. POST enriched statement to Ralph LRS
5. Return 200 with Ralph's response

Ralph receives xAPI directly via HTTP POST (not via ERB or tracking logs).

---

## S3 presigned upload flow

```
Browser → POST /packages/upload-url/ → Django returns presigned S3 URL
Browser → PUT <presigned S3 URL> → file goes directly to S3 (Django out of path)
Browser → POST /packages/register/ → Django records PackageVersion in DB
```

Presigned URL TTL: 900 seconds (15 min).
CloudFront signed URL TTL: 3600 seconds (1 hour) for content delivery.

---

## Per-LMS endpoint reference

| LMS | auth_login_url | auth_token_url | key_set_url |
|---|---|---|---|
| Open edX | `<lms>/o/lti-authorize/` | `<lms>/o/token/` | `<lms>/api/lti_consumer/v1/public_keysets/<uuid>` |
| Canvas | `.../api/lti/authorize_redirect` | `.../login/oauth2/token` | `.../api/lti/security/jwks` |
| Blackboard | `developer.bb.com/.../oidcauth` | `.../gateway/token` | `.../applications/<id>/jwks.json` |
| D2L | `<inst>/d2l/lti/authenticate` | `<inst>/core/connect/token` | `<inst>/d2l/.well-known/jwks` |

---

## Python requirements to add

```
PyLTI1p3==5.3.2
django-redis==5.4.0
cryptography==42.0.5
boto3==1.34.0
celery==5.3.6
requests==2.31.0
```

---

## Milestone 1 checklist — current focus

- [x] Scaffold Django IDA (cookiecutter-django-ida)
- [x] Push initial scaffold to GitHub
- [ ] Create `lti`, `packages`, `xapi` Django apps
- [ ] Write all models (lti/models.py, packages/models.py)
- [ ] Add PyLTI1p3 to requirements and install
- [ ] Write DjangoDbToolConf (tool_config.py in lti/)
- [ ] Write lti/views.py (lti_login, lti_launch, jwks)
- [ ] Wire lti URLs into learnxtrack/urls.py
- [ ] Write packages/views.py (presigned upload URL, post-upload register)
- [ ] Write xapi/views.py (broker endpoint)
- [ ] Add all settings to settings/production.py and settings/local.py
- [ ] Update Dockerfile: EXPOSE 8600, gunicorn bind 0.0.0.0:8600
- [ ] Run migrations
- [ ] Generate RSA key pair for LTI signing
- [ ] Register tool in Open edX Grove as first LMS test

---

## Do not do these things

- Do NOT write to Open edX tracking logs for xAPI content events
- Do NOT use event-routing-backends (ERB) for LearnXTrack content
- Do NOT change `Package.activity_iri` after a package has been published
- Do NOT let content POST xAPI statements directly to Ralph — always go through the broker
- Do NOT hardcode secrets — all credentials come from environment variables
- Do NOT use port 8000 — LearnXTrack uses 8600
- Do NOT create additional top-level Django apps without updating this file
