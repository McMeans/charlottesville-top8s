---
name: pr-review
description: PR review checklist for charlottesville-top8s (Django + Pillow graphics generator deployed on Fly.io).
---

# PR Review Checklist — charlottesville-top8s

Review the PR against the full codebase context (not just isolated diff hunks):

1. **Correctness & Graphics Pipeline**
   - Verify Django views, URLs, forms, and `templatetags` match template expectations and form field names.
   - Check Pillow/image generation paths for missing assets, bad coordinates/sizing, unhandled character names (`mysite/char_names.py`), or temp-file leaks.
   - Verify model changes include valid Django migrations and won't break existing SQLite data.

2. **Security & Secrets**
   - No hardcoded secrets, API keys, or `.env` files committed.
   - Check CSRF, auth/ownership checks on user graphics (`Graphic.user`), template escaping (XSS), and file upload/path traversal safety.
   - Verify `DEBUG`, `ALLOWED_HOSTS`, and `CSRF_TRUSTED_ORIGINS` remain safe for production (`charlottesville-top8s.fly.dev`).

3. **Deployment & Dependencies**
   - Any new Python imports must be present in `requirements.txt` and compatible with `Dockerfile` (Python 3.12) and `fly.toml`.
   - Static asset references must work with `collectstatic` and WhiteNoise.

4. **Maintainability & Regression Risk**
   - Flag silent exception swallowing, broken error responses (500s on bad user input), or dead/unreachable routes.
