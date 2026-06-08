# Project rules

## Deployment
- Deployment is via cPanel Git Version Control only. Never SSH-push or FTP-upload directly to the live docroot.
- The user triggers deploys from cPanel. Claude does not deploy.
- `.cpanel.yml` is load-bearing — propose changes as a diff and wait for review before committing.

## Repository hygiene
- Never commit secrets: `.env`, API keys, DB passwords, SMTP creds, `wp-config.php`-style files. If in doubt, ignore.
- Never commit `error_log`, server-generated caches, uploads, or user-generated content.
- No force-push to the deployment branch. No rewriting deployed history.
- Don't commit binaries >1MB without flagging.

## Editing
- The local tree mirrors the docroot 1:1. No build step.
- Don't edit files directly on the server — round-trip through git so the repo stays the source of truth.
- `.htaccess` changes can break the live site immediately on deploy — flag any change to it explicitly.

## Verification
- Before suggesting a commit, test locally (PHP built-in server or XAMPP) when behavior changes.
- If a change can't be tested locally, say so rather than claiming it works.
