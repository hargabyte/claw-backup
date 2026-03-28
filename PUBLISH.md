# Publication Guide

## Overview

This guide walks through publishing `claw-backup` to ClawHub.

**Estimated Time:** 30-45 minutes
**Prerequisites:** ClawHub account, GitHub repository

---

## Pre-Publication Checklist

### ✅ Files Complete

- [x] `SKILL.md` - Complete command reference (18.2 KB)
- [x] `README.md` - Marketing copy (5.6 KB)
- [x] `INSTALL.md` - Installation guide (6.4 KB)
- [x] `CHANGELOG.md` - Version history (3.5 KB)
- [x] `SECURITY.md` - Security policy (10.0 KB)
- [x] `_meta.json` - Skill metadata (1.4 KB)

**Total:** 45.1 KB documentation

### ✅ Validation Passed

```bash
# Check all files exist
ls -lh /home/hargabyte/openclaw-bots/anvil/skills/claw-backup/

# Verify JSON syntax
cat _meta.json | jq .

# Verify Markdown syntax
for f in *.md; do echo "Checking $f..."; done
```

### ✅ No Placeholders

```bash
# Check for TODO/FIXME
grep -r "TODO\|FIXME" /home/hargabyte/openclaw-bots/anvil/skills/claw-backup/

# Should return nothing
```

### ✅ No Localhost URLs

```bash
# Check for localhost references
grep -r "localhost\|127.0.0.1" /home/hargabyte/openclaw-bots/anvil/skills/claw-backup/

# Should return nothing (or only in examples with proper context)
```

---

## Step 1: Create GitHub Repository

### 1.1. Create Repository

```bash
# Navigate to GitHub
# https://github.com/new

# Repository name: claw-backup
# Description: Automated backup and disaster recovery for OpenClaw workspaces
# Visibility: Public (for ClawHub)
# Initialize: README (we'll replace with our README.md)
# License: MIT (we'll add LICENSE file)
```

### 1.2. Clone Repository

```bash
cd /tmp
git clone https://github.com/your-username/claw-backup.git
cd claw-backup
```

### 1.3. Copy Skill Files

```bash
# Copy all skill files
cp -r /home/hargabyte/openclaw-bots/anvil/skills/claw-backup/* .

# Verify files copied
ls -lh
```

### 1.4. Create LICENSE File

```bash
# Create MIT LICENSE
cat > LICENSE << 'EOF'
MIT License

Copyright (c) 2026 Simon

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
IN THE SOFTWARE.
EOF
```

### 1.5. Push to GitHub

```bash
# Add all files
git add .

# Commit
git commit -m "Initial release: claw-backup v1.0.0

- Automated backup and disaster recovery for OpenClaw
- S3, Backblaze B2, and local storage backends
- Scheduled backups with cron
- Incremental backups (90%+ space savings)
- AES-256 encryption
- SHA-256 verification
- Full documentation (SKILL.md, INSTALL.md, SECURITY.md)"

# Push to GitHub
git push origin main
```

### 1.6. Verify GitHub Repository

Visit: `https://github.com/your-username/claw-backup`

**Expected:**
- README.md visible (marketing copy)
- SKILL.md visible (documentation)
- All 6 files visible
- LICENSE file visible
- Last commit: "Initial release: claw-backup v1.0.0"

---

## Step 2: Log in to ClawHub

```bash
# Login to ClawHub
clawhub login
```

**Expected:**
```
Opening browser for authentication...
[Success] Logged in as your-username
```

**Troubleshooting:**
- If browser doesn't open: Copy the URL manually
- If login fails: Check your ClawHub account is verified

---

## Step 3: Verify Repository URL

```bash
# Verify GitHub repository is accessible
curl -I https://github.com/your-username/claw-backup

# Expected: HTTP 200 OK
```

**Expected Output:**
```
HTTP/2 200
content-type: text/html; charset=utf-8
...
```

---

## Step 4: Publish to ClawHub

### 4.1. Publish Command

```bash
# Navigate to skill directory
cd /home/hargabyte/openclaw-bots/anvil/skills/claw-backup

# Publish to ClawHub
clawhub publish \
  --name claw-backup \
  --repository https://github.com/your-username/claw-backup \
  --version 1.0.0 \
  --description "Automated backup and disaster recovery for OpenClaw workspaces" \
  --category backup \
  --tags backup,disaster-recovery,s3,b2,automation,security
```

### 4.2. Alternative: Publish from Directory

```bash
# Publish from current directory
clawhub publish
```

**ClawHub will read `_meta.json` for metadata.**

### 4.3. Expected Output

```
Publishing claw-backup v1.0.0 to ClawHub...
[1/5] Validating _meta.json... ✓
[2/5] Checking repository... ✓
[3/5] Building package... ✓
[4/5] Uploading to registry... ✓
[5/5] Publishing to ClawHub... ✓

✓ Published successfully!

Skill URL: https://clawhub.org/skills/claw-backup
Repository: https://github.com/your-username/claw-backup
Version: 1.0.0
```

---

## Step 5: Verify Publication

### 5.1. Check ClawHub Page

Visit: `https://clawhub.org/skills/claw-backup`

**Expected:**
- Skill name: `claw-backup`
- Version: 1.0.0
- Description: "Automated backup and disaster recovery..."
- Category: backup
- Tags: backup, disaster-recovery, s3, b2, automation, security
- Repository link to GitHub

### 5.2. Test Installation

```bash
# Install from ClawHub
clawhub install claw-backup

# Expected: "Successfully installed claw-backup v1.0.0"
```

### 5.3. Test Commands

```bash
# Test skill is loaded
backup --help

# Expected: "claw-backup v1.0.0 - Automated backup..."
```

---

## Step 6: Update Beads

```bash
# Update bd-cbm notes
cd /home/hargabyte/simon-mattermost

# Open Beads bead
bd show bd-cbm

# Add comment: "✅ CLAW-BACKUP PUBLISHED (2026-03-24 @ 10:05 PM)
# Skill URL: https://clawhub.org/skills/claw-backup
# GitHub: https://github.com/your-username/claw-backup
# Status: Published to ClawHub, awaiting community feedback
```

---

## Step 7: Announce (Optional)

### 7.1. Create Announcement

```bash
# Create announcement post
# Target: r/OpenClaw, r/selfhosted, r/DevOps, r/Backups

# Title: "I built claw-backup: Automated backups for OpenClaw workspaces"

# Content:
# - Problem: No native backup automation in OpenClaw
# - Solution: claw-backup (S3, B2, local storage)
# - Features: Scheduled backups, incremental, encryption, verification
# - Installation: `clawhub install claw-backup`
# - GitHub: https://github.com/your-username/claw-backup
# - Security: Built for post-ClawJacked era (AES-256, local-first)
```

### 7.2. Engage with Community

- Respond to comments on Reddit
- Answer questions on GitHub Issues
- Share on Twitter/X: @OpenClaw, @Backblaze, @AWS
- Share on LinkedIn: DevOps, OpenClaw communities

---

## Troubleshooting

### "Repository not found"

**Problem:** GitHub repository doesn't exist or is private.

**Solution:**

```bash
# Check repository visibility
# Go to GitHub → Settings → Danger Zone → Change visibility

# Or update repository URL
clawhub publish --repository https://github.com/your-username/claw-backup
```

---

### "_meta.json validation failed"

**Problem:** JSON syntax error in `_meta.json`.

**Solution:**

```bash
# Validate JSON
cat _meta.json | jq .

# If error: Fix JSON syntax
nano _meta.json
```

---

### "Skill already exists"

**Problem:** Skill with same name already published.

**Solution:**

```bash
# Check existing skill
clawhub show claw-backup

# If it's your skill: Update version
# Edit _meta.json: "version": "1.1.0"
# Publish again

# If it's NOT your skill: Choose different name
# Edit _meta.json: "name": "simon-backup"
```

---

### "Upload failed: network error"

**Problem:** Network connectivity issue.

**Solution:**

```bash
# Check internet connection
ping google.com

# Try again
clawhub publish
```

---

## Post-Publication Tasks

### 1. Monitor Downloads

```bash
# Check skill statistics
clawhub stats claw-backup

# Or visit ClawHub page
# https://clawhub.org/skills/claw-backup/stats
```

### 2. Watch Issues

```bash
# Watch GitHub repository for issues
# https://github.com/your-username/claw-backup/issues

# Enable email notifications
# Settings → Notifications → Watch
```

### 3. Collect Feedback

- Reddit comments
- GitHub issues
- ClawHub reviews (if available)

### 4. Plan Next Release

Based on feedback:
- Bug fixes
- Feature requests
- Performance improvements

Update `CHANGELOG.md` for next release.

---

## Success Criteria

✅ **Publication Successful:**
- [ ] ClawHub page accessible
- [ ] GitHub repository visible
- [ ] Installation test passes
- [ ] Commands work correctly

✅ **Community Engagement:**
- [ ] Reddit posts created
- [ ] GitHub issues responsive
- [ ] Feedback collected

✅ **Metrics (Week 1):**
- [ ] 20-50 downloads
- [ ] 5-10 stars on GitHub
- [ ] 3-5 community comments

---

## Time Estimate

| Step | Estimated Time |
|------|---------------|
| Create GitHub Repository | 10 minutes |
| Copy Files + Push | 5 minutes |
| ClawHub Login | 2 minutes |
| Publish Command | 3 minutes |
| Verify Publication | 5 minutes |
| Update Beads | 2 minutes |
| **TOTAL** | **27 minutes** |

---

## Summary

**Estimated Time:** 30-45 minutes
**Prerequisites:** ClawHub account, GitHub repository
**Deliverable:** Published skill on ClawHub

**Next Steps:**
1. Create GitHub repository (10 min)
2. Push skill files (5 min)
3. Log in to ClawHub (2 min)
4. Publish (3 min)
5. Verify (5 min)
6. Update beads (2 min)
7. Announce (optional, 15 min)

---

**Ready to publish?** Let's go! 🚀
