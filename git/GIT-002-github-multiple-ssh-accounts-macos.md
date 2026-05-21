# GIT-002 — GitHub Multiple SSH Accounts Setup on macOS

**Domain:** Git Workflow
**Date:** 2026-05-21
**Tags:** `#git` `#ssh` `#github` `#macos`

---

## Context

When working with both personal and organization GitHub accounts on the same machine, using HTTPS remotes causes PAT (Personal Access Token) conflicts and permission errors. SSH with per-account host aliases solves this cleanly, and using port 443 handles networks that block port 22.

---

## Core Idea

Create two separate SSH keys, map each to a named Host alias in `~/.ssh/config`, then use that alias in every `git clone` / `git remote` URL instead of `github.com`.

---

## Details

### 1. Generate SSH Keys

**Personal Account**
```bash
ssh-keygen -t ed25519 -C "personal-github" -f ~/.ssh/id_ed25519_personal
```

**Organization Account**
```bash
ssh-keygen -t ed25519 -C "org-github" -f ~/.ssh/id_ed25519_org
```

---

### 2. Add SSH Keys to ssh-agent

```bash
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_personal
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_org

# Verify loaded keys
ssh-add -l
```

---

### 3. Configure SSH

Edit `~/.ssh/config`:

```
Host github-personal
  HostName ssh.github.com
  User git
  Port 443
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes
  UseKeychain yes
  AddKeysToAgent yes

Host github-org
  HostName ssh.github.com
  User git
  Port 443
  IdentityFile ~/.ssh/id_ed25519_org
  IdentitiesOnly yes
  UseKeychain yes
  AddKeysToAgent yes
```

> Port 443 is used instead of 22 to work on networks that block standard SSH.

---

### 4. Fix Permissions

```bash
chmod 600 ~/.ssh/id_ed25519_personal
chmod 600 ~/.ssh/id_ed25519_org
chmod 644 ~/.ssh/config
```

---

### 5. Add Public Keys to GitHub

```bash
# Copy each public key and add to the matching GitHub account
cat ~/.ssh/id_ed25519_personal.pub
cat ~/.ssh/id_ed25519_org.pub
```

Add at: `https://github.com/settings/keys`

> SSH keys are added to a GitHub **account**, not a repository.

---

### 6. Test Connections

```bash
ssh -T github-personal
ssh -T github-org
# Expected: Hi <username>! You've successfully authenticated...
```

---

### 7. Clone Repositories

```bash
# Personal
git clone git@github-personal:USERNAME/repository.git

# Organization
git clone git@github-org:ORG_NAME/repository.git
```

> Never use `git@github.com:` — always use the Host alias (`github-personal` / `github-org`).

---

### 8. Verify Remote URL

```bash
git remote -v
# Expected:
# origin  git@github-personal:ngiabsadab/solar-irri.git
# origin  git@github-org:company/repository.git
```

---

### 9. Fix Existing HTTPS Repositories

If push fails with `remote: Permission denied` or `403`:

```bash
# Check current remote
git remote -v
# If it shows https://github.com/... it needs to be changed

# Personal repo
git remote set-url origin git@github-personal:ngiabsadab/REPO.git

# Org repo
git remote set-url origin git@github-org:ORG_NAME/REPO.git

git push -u origin main
```

---

### 10. Optional: Git Identity Separation

`~/.gitconfig`
```ini
[includeIf "gitdir:~/workspace/company/"]
    path = ~/.gitconfig-company
[includeIf "gitdir:~/workspace/personal/"]
    path = ~/.gitconfig-personal
```

`~/.gitconfig-company`
```ini
[user]
    name = Sarawut Ngiabsadab
    email = work@company.com
```

`~/.gitconfig-personal`
```ini
[user]
    name = Sarawut Ngiabsadab
    email = personal@email.com
```

---

## Trade-offs / Gotchas

- Must always use the Host alias in remote URLs — `git@github.com:` will pick the wrong key or fail
- If you forget `--apple-use-keychain`, the key won't persist after reboot on macOS
- `IdentitiesOnly yes` is critical — without it, SSH may try other loaded keys and confuse GitHub

**Troubleshooting**

```bash
# Check which config SSH resolves for a host
ssh -G github-personal

# Verbose debug — look for "Offering public key" and "Authenticated"
ssh -vT github-personal
```

---

## Related Notes

- [[GIT-001]] —
- [[EP-XXX]] — CI/CD identity setup

---

## References

- [GitHub: Using multiple accounts](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
