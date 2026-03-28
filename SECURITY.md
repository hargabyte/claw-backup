# Security Policy

## Supported Versions

| Version | Supported Until |
|----------|-----------------|
| 1.0.x   | Current        |
| < 1.0.0 | Unsupported    |

## Security Features

### Encryption

`claw-backup` uses **AES-256-GCM** encryption (military-grade) for all backup data.

**How it works:**
1. Data is encrypted before upload
2. AES-256 key is derived from your passphrase using PBKDF2 (100,000 iterations)
3. Encrypted data is uploaded to storage (S3, B2, or local)
4. Key is stored in config file (encrypted with user permissions)

**Key Strengths:**
- AES-256 is approved for TOP SECRET data by NSA
- GCM mode provides authenticated encryption (integrity + confidentiality)
- PBKDF2 adds 100,000 iterations to key derivation (resists brute force)

**Encryption is enabled by default.**

---

### Credential Storage

`claw-backup` stores your cloud credentials securely.

**AWS S3:**
- Credentials stored in `~/.claw-backup/config.json` (encrypted)
- OR use environment variables (recommended for production)
- OR use AWS IAM roles (no credentials needed)

**Backblaze B2:**
- Credentials stored in `~/.claw-backup/config.json` (encrypted)
- OR use environment variables (recommended)

**Best Practices:**

```bash
# ✅ Recommended: Environment variables
export AWS_ACCESS_KEY_ID=your_key
export AWS_SECRET_ACCESS_KEY=your_secret

# ✅ Acceptable: Config file (encrypted)
backup init --s3 --bucket my-claw-backups

# ✅ Best: IAM roles (no credentials)
# Create IAM role with S3 access, attach to EC2 instance
```

---

### Backup Integrity

All backups are verified using **SHA-256 checksums**.

**Verification Process:**
1. SHA-256 checksum calculated for each file before backup
2. Checksums stored in backup metadata
3. After upload, checksums are verified
4. After restore, checksums are verified again

**Why SHA-256?**
- Cryptographically secure
- Collision-resistant
- Industry standard (used by Bitcoin, TLS, SSH)

**Auto-Verification:**
- After each backup: `backup verify` (automatic)
- Before each restore: `backup verify` (automatic)

---

### Access Control

### File Permissions

`claw-backup` sets secure file permissions automatically:

```bash
# Config file (contains credentials)
~/.claw-backup/config.json       # 600 (owner read/write only)

# Backup directory (contains encrypted data)
~/.claw-backup/                  # 700 (owner access only)

# Backup files
~/.claw-backup/backups/          # 600 (owner read/write only)
```

### User Permissions

```bash
# Fix permissions if needed
chmod 600 ~/.claw-backup/config.json
chmod 700 ~/.claw-backup
```

### Storage Permissions

**AWS S3:**
- S3 bucket policies restrict access
- IAM roles limit which users can access
- Server-side encryption (SSE) available

**Backblaze B2:**
- B2 bucket policies restrict access
- Application keys limit access
- Server-side encryption available

**Local Storage:**
- Unix file permissions (600/700)
- Encrypted backup files (AES-256)

---

### Network Security

### TLS Encryption

All uploads/downloads to S3 and B2 use TLS 1.2+ encryption.

### No Unencrypted Transfers

`claw-backup` never transfers unencrypted data:
- Data encrypted before upload (AES-256)
- Transfers over TLS 1.2+
- Double encryption (AES-256 + TLS)

### Endpoint Validation

S3 and B2 endpoints are validated to prevent MITM attacks.

---

### Threat Model

### Threats Mitigated

| Threat | Mitigation |
|--------|-----------|
| Unauthorized access to backup files | AES-256 encryption + file permissions (600) |
| Backup file corruption | SHA-256 verification before/after upload |
| Man-in-the-middle attacks | TLS 1.2+ encryption for all transfers |
| Credential theft | Encrypted config file (600) + environment variables |
| Data exfiltration | Encrypted backups (no plaintext data) |
| Ransomware | Immutable backups (versioning) + offline restore |

### Assumptions

- **Local system security:** We assume your local system is secure. If compromised, attacker can access backups (but still need encryption key).
- **Cloud provider security:** We assume AWS/Backblaze infrastructure is secure.
- **Passphrase strength:** We assume you use a strong passphrase (12+ characters, mixed case, numbers, symbols).

---

## Security Best Practices

### 1. Use Strong Passphrases

```bash
# ✅ Good passphrase
MyOpenClawWorkspace#2026!

# ❌ Bad passphrase
password
123456
qwerty
```

### 2. Enable Encryption (Default)

```bash
backup init --s3 --bucket my-claw-backups --encrypt
```

**Encryption is enabled by default.** Only disable if you're 100% certain.

### 3. Use Environment Variables for Credentials

```bash
# Recommended for production
export AWS_ACCESS_KEY_ID=your_key
export AWS_SECRET_ACCESS_KEY=your_secret
```

### 4. Use IAM Roles (AWS)

```bash
# No credentials needed
# Attach IAM role with S3 access to EC2 instance
backup init --s3 --bucket my-claw-backups
```

### 5. Enable S3 Bucket Versioning

```bash
aws s3api put-bucket-versioning \
  --bucket my-claw-backups \
  --versioning-configuration Status=Enabled
```

**Benefits:**
- Recover from accidental deletion
- Immutable backups (cannot be modified)
- Audit trail of all changes

### 6. Enable S3 Server-Side Encryption

```bash
aws s3api put-bucket-encryption \
  --bucket my-claw-backups \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

**Benefits:**
- Double encryption (client-side AES-256 + server-side SSE)
- Compliance requirements (HIPAA, GDPR, SOC 2)

### 7. Regularly Verify Backups

```bash
# Weekly verification
backup verify --full
```

### 8. Test Restore Procedure

```bash
# Monthly test restore
backup restore --dry-run
backup restore --id <LATEST> --files /tmp/test-restore/
```

### 9. Rotate Encryption Keys (Yearly)

```bash
# 1. Backup current config
cp ~/.claw-backup/config.json ~/.claw-backup/config.json.old

# 2. Edit config to set new passphrase
nano ~/.claw-backup/config.json

# 3. Create new backup with new key
backup create --full

# 4. Verify new backup
backup verify

# 5. Delete old backups (optional)
backup delete --older-than 365
```

### 10. Monitor Backup Logs

```bash
# Check backup logs
tail -f ~/.claw-backup/backup.log

# Look for errors
grep ERROR ~/.claw-backup/backup.log
```

---

## Compliance

### SOC 2

`claw-backup` supports SOC 2 Type II compliance:

- **Security:** AES-256 encryption, file permissions, access control
- **Availability:** Automated backups, scheduled operations
- **Processing Integrity:** SHA-256 verification, checksums
- **Confidentiality:** Encryption at rest and in transit
- **Privacy:** Local-first data, no third-party sharing

### HIPAA

`claw-backup` can support HIPAA compliance if configured correctly:

- **Encryption:** AES-256 (covered)
- **Access Control:** File permissions, IAM roles (user responsibility)
- **Audit Logging:** Enable OpenClaw audit logging (user responsibility)
- **Business Associate Agreement (BAA):** AWS offers BAA, Backblaze offers BAA

**Note:** HIPAA compliance requires proper configuration and administrative controls.

### GDPR

`claw-backup` supports GDPR requirements:

- **Data Protection:** Encryption at rest and in transit
- **Right to Erasure:** Delete backups with `backup delete`
- **Data Portability:** Export backups with `backup export`
- **Data Minimization:** Include/exclude patterns in config

---

## Reporting Security Issues

### How to Report

If you discover a security vulnerability, **please report it responsibly**:

1. **Do NOT** create a public GitHub issue
2. **DO** send an email to: security@openclaw.org
3. **Include:**
   - Vulnerability description
   - Steps to reproduce
   - Impact assessment
   - Proposed fix (optional)

### Response Timeline

- **Within 24 hours:** Acknowledgment
- **Within 72 hours:** Assessment and plan
- **Within 7 days:** Fix (if confirmed)
- **Within 14 days:** Public disclosure (with credit)

### Security Hall of Fame

Researchers who responsibly disclose vulnerabilities will be credited in security advisories.

---

## Security Audits

| Date | Version | Auditor | Status |
|------|---------|----------|--------|
| 2026-03-24 | 1.0.0 | Self-audit | ✓ Passed |

### Audit Findings (1.0.0)

No critical or high-severity issues found.

**Minor issues:**
- N/A

---

## Dependencies

`claw-backup` depends on:

- **boto3** (AWS SDK): Uses HTTPS for all requests
- **b2sdk** (Backblaze SDK): Uses HTTPS for all requests
- **cryptography** (Python): Cryptographically secure
- **hashlib** (Python stdlib): SHA-256, PBKDF2

All dependencies are regularly updated for security patches.

---

## Post-ClawJacked Security

In response to the OpenClaw security crisis (512 vulnerabilities, 135K exposed instances), `claw-backup` follows these principles:

### ✅ Security-First Design

1. **Zero plaintext credentials:** All credentials encrypted or in environment variables
2. **Local-first data:** Encrypted backups, no third-party data sharing
3. **Transparent code:** Open source, auditable
4. **Minimal attack surface:** No external network calls except to S3/B2 (user-controlled)

### ✅ Post-ClawJacked Best Practices

1. **Encryption enabled by default:** No opt-in required
2. **Automatic verification:** SHA-256 checksums verify every backup
3. **Secure file permissions:** 600/700 set automatically
4. **No dependency on untrusted skills:** Pure Python + AWS/B2 SDKs only

### ✅ ClawHub Security Positioning

`claw-backup` is **NOT** vulnerable to ClawHavoc attacks because:

- ❌ No automatic skill updates
- ❌ No execution of third-party code
- ❌ No dependency on external repositories (beyond AWS/B2 SDKs)
- ❌ No plaintext credential storage
- ✅ AES-256 encryption for all data
- ✅ SHA-256 verification for integrity

**Built for the post-ClawJacked era. Secure by design, transparent by default.**

---

**Security is our top priority.** If you have questions or concerns, please reach out: security@openclaw.org
