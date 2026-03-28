# Installation Guide

## Installation

### Via ClawHub (Recommended)

```bash
clawhub install claw-backup
```

### From Source

```bash
# Clone repository
git clone https://github.com/simon/claw-backup.git
cd claw-backup

# Install skill
claw skill install .
```

## Requirements

### System Requirements

- **OpenClaw:** v2026.1.0 or higher
- **Python:** 3.8 or higher (for dependencies)
- **Disk Space:** 100 MB minimum (skill + config)
- **Network:** Internet connection (for cloud backups)

### Check Your OpenClaw Version

```bash
openclaw --version
```

### Check Python Version

```bash
python3 --version
```

## Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| Linux | ✅ Supported | Tested on Ubuntu 20.04+, Debian 11+ |
| macOS | ✅ Supported | Tested on macOS 12+ (Monterey) |
| Windows | ✅ Supported | Tested on Windows 10+ |

---

## Setup

### Step 1: Initialize Backup Configuration

Choose one of the following storage backends:

#### Option A: Local Storage (Simplest)

No credentials required, uses your local disk.

```bash
backup init --path ~/.claw-backup
```

**Pros:** Simplest setup, no credentials, fast
**Cons:** No offsite redundancy, disk space required

---

#### Option B: AWS S3 (Recommended)

Cloud storage with automatic redundancy.

```bash
# Prerequisite: AWS credentials
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-west-2

# Initialize S3 backend
backup init --s3 --bucket my-claw-backups --region us-west-2
```

**Setup AWS Credentials:**

```bash
# Option 1: AWS CLI (recommended)
aws configure

# Option 2: Environment variables
export AWS_ACCESS_KEY_ID=AKIA...
export AWS_SECRET_ACCESS_KEY=...
```

**Create S3 Bucket:**

```bash
# Using AWS CLI
aws s3 mb s3://my-claw-backups --region us-west-2

# Using AWS Console
# 1. Go to https://console.aws.amazon.com/s3/
# 2. Click "Create bucket"
# 3. Enter bucket name: my-claw-backups
# 4. Select region: us-west-2
# 5. Click "Create bucket"
```

**Pros:** Automatic redundancy, global availability, versioning
**Cons:** Requires AWS account, cost (~$0.50/month for 20GB)

---

#### Option C: Backblaze B2 (Cheapest Cloud)

Cheapest cloud storage option.

```bash
# Prerequisite: B2 credentials
export B2_APPLICATION_KEY_ID=your_key_id
export B2_APPLICATION_KEY=your_application_key

# Initialize B2 backend
backup init --b2 --bucket my-claw-backups --key-id <KEY_ID> --key <APPLICATION_KEY>
```

**Setup B2 Credentials:**

1. Go to https://secure.backblaze.com/b2_buckets.htm
2. Click "Create a Bucket"
3. Enter bucket name: `my-claw-backups`
4. Click "Create Bucket"
5. Click "App Keys" → "Add a New Application Key"
6. Give it a name and select the bucket
7. Copy `keyID` and `applicationKey`

**Pros:** Cheapest cloud storage ($0.005/GB), simple setup
**Cons:** Less global availability than S3

---

### Step 2: Create First Backup

```bash
# Full backup
backup create

# Verify backup succeeded
backup verify
```

**Expected Output:**

```
Creating backup...
Workspace: ~/.openclaw
Size: 512.3 MB
Compressed: 124.7 MB (75% reduction)
Upload time: 2m 34s
Backup ID: 20260324-140522
Status: ✓ Complete

Verifying backup...
Checksum: SHA-256 verified
Status: ✓ Backup verified
```

---

### Step 3: Schedule Automatic Backups

```bash
# Daily backup at 2 AM
backup schedule --cron "0 2 * * *"

# Check schedule status
backup schedule --status
```

**Common Schedules:**

| Schedule | Cron Expression | Use Case |
|----------|-----------------|----------|
| Daily at 2 AM | `0 2 * * *` | Recommended for most users |
| Hourly | `0 * * * *` | Development/频繁 changes |
| Weekly (Sunday 3 AM) | `0 3 * * 0` | Low-activity workspaces |
| Monthly (1st at midnight) | `0 0 1 * *` | Long-term archival |

---

## Configuration

### Config File Location

`~/.claw-backup/config.json`

### Edit Configuration

```bash
# Open config file
nano ~/.claw-backup/config.json

# Or use environment variables
export CLAW_BACKUP_ENCRYPTION_KEY=your_32_byte_key
```

### Common Configuration Options

```json
{
  "encryption": {
    "enabled": true,
    "algorithm": "AES-256"
  },
  "compression": {
    "enabled": true,
    "level": 6
  },
  "backup": {
    "include": [
      "~/.openclaw/",
      "~/.clawhub/",
      "~/.openclaw-workspaces/"
    ],
    "exclude": [
      "*/logs/*",
      "*/cache/*",
      "*/tmp/*"
    ]
  },
  "schedule": {
    "enabled": true,
    "cron": "0 2 * * *",
    "retention_days": 30
  }
}
```

---

## Troubleshooting

### "AWS credentials not found"

**Problem:** AWS credentials not configured.

**Solution:**

```bash
# Set AWS credentials
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key

# OR configure using AWS CLI
aws configure
```

---

### "Permission denied: ~/.claw-backup"

**Problem:** Directory permissions issue.

**Solution:**

```bash
# Fix permissions
chmod 700 ~/.claw-backup
sudo chown $USER:$USER ~/.claw-backup
```

---

### "S3 bucket not found"

**Problem:** S3 bucket doesn't exist.

**Solution:**

```bash
# Create bucket using AWS CLI
aws s3 mb s3://my-claw-backups --region us-west-2
```

---

### "Backup failed: disk space insufficient"

**Problem:** Not enough disk space.

**Solution:**

```bash
# Check disk space
df -h

# Clean up old backups
backup delete --older-than 30

# OR use cloud storage instead
backup init --s3 --bucket my-claw-backups
```

---

## Verification

### Test Backup

```bash
# Create backup
backup create

# Verify integrity
backup verify

# List backups
backup list --detailed
```

### Test Restore

```bash
# List backups
backup restore --list

# Dry-run restore (no changes)
backup restore --dry-run

# Restore to temporary location (safe test)
backup restore --id <BACKUP_ID> --files /tmp/test-restore/
```

---

## Uninstallation

```bash
# Remove skill
claw skill uninstall claw-backup

# Optionally remove backup data
rm -rf ~/.claw-backup

# Optionally remove S3 bucket (use with caution)
aws s3 rb s3://my-claw-backups --force
```

---

## Next Steps

1. **Review Configuration:** Edit `~/.claw-backup/config.json` to customize
2. **Test Restore:** Verify you can restore successfully
3. **Set Retention Policy:** Configure automatic cleanup of old backups
4. **Monitor Backups:** Check `backup list` periodically

For full documentation, see [SKILL.md](SKILL.md).

---

**Need help?** https://github.com/simon/claw-backup/issues
