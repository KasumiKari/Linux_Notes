
# APT Troubleshooting: VSCodium GPG Key Error (NO_PUBKEY)

## 1. Incident Overview

| Parameter | Value |
|---|---|
| Date | 2026-12-07 |
| Status | Resolved |
| Operating System | Debian-based Linux |
| Component | APT Package Manager |
| Repository | VSCodium |
| Error | NO_PUBKEY |
| Key ID | 54678CF75A278D9C |
| Category | Package Management / Security |

## 2. Problem Description

While updating the package index using:

```bash
sudo apt update
```

APT failed to verify the digital signature of the VSCodium
repository because the required public GPG key was unavailable
to the verification process.

### Error Output

```text
Err:5 https://download.vscodium.com/debs vscodium InRelease
  The following signatures couldn't be verified because
  the public key is not available:
  NO_PUBKEY 54678CF75A278D9C

W: GPG error: https://download.vscodium.com/debs
   vscodium InRelease

E: The repository is not signed.

N: Updating from such a repository can't be done securely,
   and is therefore disabled by default.
```

## 3. Root Cause Analysis

APT uses cryptographic signatures to authenticate repository
metadata and establish a chain of trust.

The required public key was unavailable to APT, preventing
successful signature verification.

Possible underlying causes:

- Missing GPG public key.
- Incorrect keyring configuration.
- Repository signing key rotation.
- Corrupted or inaccessible keyring file.
- Incorrect Signed-By configuration.

The exact underlying cause was not independently confirmed.

The error does not necessarily mean that the repository
is unsigned. It means that APT could not authenticate it
using the available trusted keys.

## 4. Impact

- VSCodium repository metadata could not be authenticated.
- APT rejected the repository update.
- New VSCodium package versions could not be reliably
  retrieved through this repository.

This behaviour is an intentional security mechanism.

## 5. Resolution

### Step 1: Restore the repository GPG key

Retrieve the public key from the source referenced in the
official VSCodium installation documentation:

```bash
wget -qO - https://gitlab.com/paulcarroty/vscodium-deb-rpm-repo/raw/master/pub.gpg \
    | gpg --dearmor \
    | sudo dd of=/usr/share/keyrings/vscodium-archive-keyring.gpg
```

### Step 2: Set file permissions

```bash
sudo chmod 644 /usr/share/keyrings/vscodium-archive-keyring.gpg
```

The keyring must be readable by APT.

### Step 3: Update the package index

```bash
sudo apt update
```

## 6. Result

The issue was resolved after restoring the repository key.

- [x] Repository authentication restored.
- [x] APT update completed successfully, as reported.
- [x] Signature verification remained enabled.
- [x] No application reinstallation required.

## 7. Additional Diagnostic Commands

These commands are useful if restoring the key does not
resolve the problem.

### Locate repository configuration

```bash
grep -Ri -n "vscodium" \
    /etc/apt/sources.list \
    /etc/apt/sources.list.d/
```

### Inspect the public key

```bash
gpg --show-keys \
    --with-fingerprint \
    --keyid-format long \
    /usr/share/keyrings/vscodium-archive-keyring.gpg
```

Compare the full fingerprint with a trusted upstream source.

### Check keyring permissions

```bash
ls -l /usr/share/keyrings/vscodium-archive-keyring.gpg
```

### Enable signature verification debugging

```bash
sudo apt-get -o Debug::Acquire::gpgv=true update
```

### Check repository configuration

Example DEB822 configuration:

File: `/etc/apt/sources.list.d/vscodium.sources`

```yaml
Types: deb
URIs: https://download.vscodium.com/debs
Suites: vscodium
Components: main
Architectures: amd64 arm64
Signed-By: /usr/share/keyrings/vscodium-archive-keyring.gpg
```

The Signed-By path must match the actual keyring location.

## 8. How APT Signature Verification Works

```mermaid
flowchart TD
    A[APT Update] --> B[Download InRelease]
    B --> C[Locate configured keyring]
    C --> D{Required public key available?}
    D -->|No| E[NO_PUBKEY error]
    D -->|Yes| F{Valid signature?}
    F -->|No| G[Reject repository metadata]
    F -->|Yes| H[Verify package index hashes]
    H --> I[Accept authenticated package indexes]
    E --> G
```

APT authenticates repository metadata through its digital
signature. The authenticated metadata contains hashes used
to verify package indexes, which in turn contain package hashes.

This establishes a chain of trust from the repository signing
key to the downloaded package.

## 9. Security Considerations

Do not bypass signature verification using:

- `trusted=yes`
- `--allow-unauthenticated`
- `Acquire::AllowInsecureRepositories=true`

Avoid the deprecated `apt-key add` approach.

Use repository-specific keyrings and Signed-By configuration
to limit the scope of trust.

Always retrieve signing keys from trusted upstream sources.

## 10. Lessons Learned

- APT repository authentication and package integrity.
- GPG public keys and digital signatures.
- Repository-specific keyring management.
- Linux file permissions.
- DEB822 repository configuration.
- Software supply chain security.
- Security-preserving troubleshooting.

The correct approach is to restore the trust mechanism
rather than disable the security control that detected
the problem.

## 11. References

- [VSCodium Installation Documentation](https://vscodium.com/install)
- [Debian Third-Party Repository Guidelines](https://wiki.debian.org/DebianRepository/UseThirdParty)
- [APT Security Manual](https://manpages.debian.org/apt-secure)
- [APT Sources List Manual](https://manpages.debian.org/sources.list)
- [GnuPG Documentation](https://gnupg.org/documentation/)

---

Tags: Linux, APT, GPG, Debian, Ubuntu, VSCodium,
Troubleshooting, Security, DevOps, Package Management
