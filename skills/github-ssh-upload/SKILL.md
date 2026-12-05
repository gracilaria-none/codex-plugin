---
name: github-ssh-upload
description: Use when a user asks to push, fetch, or clone a GitHub repository, create a branch or PR through Git, or diagnose GitHub Git authentication. Prefer an existing SSH identity and verify the remote result.
---

# GitHub Git transfers with SSH first

Use this skill for Git transport to GitHub, including `push`, `fetch`, and `clone`. GitHub API calls, release asset uploads, and browser uploads use their own supported authentication methods.

## Preserve credentials and intent

- Never reveal, copy, commit, or upload a private key. Use it only through SSH or `ssh-agent`. Read public keys and fingerprints when needed.
- Never place a token in a remote URL, command argument, shell history, or log. Do not disable host-key or TLS verification.
- A request to push authorizes the requested Git operation. It does not authorize creating or registering a key, changing account settings, rewriting persistent remotes, changing global Git configuration, or force-pushing. Get explicit confirmation before those changes.
- Prefer a one-time SSH URL for a push when the configured remote is HTTPS. Change the repository remote only when needed and after explaining the change.
- Inspect the current branch, working tree, destination repository, and commit before pushing. Do not guess `OWNER/REPO`, branch names, or which commit the user intends to send. Avoid printing credential-bearing remote URLs. Redact credentials before showing remote details.
- Push commits only. If the working tree has uncommitted changes, explain that they are not part of the push and do not create a commit unless the user requested one.

## Find an existing SSH identity

Check identities in this order and stop when one authenticates to GitHub and has access to the target repository:

1. Loaded agent identities with `ssh-add -l`. Test the agent before looking for key files.
2. The effective `github.com` identity from `ssh -G github.com` and the user's SSH config.
3. A key or `core.sshCommand` explicitly configured for the repository or supplied by the user.
4. Standard local public keys such as `id_ed25519.pub`, `id_ecdsa.pub`, and `id_rsa.pub`. Use `ssh-keygen -lf <public-key>` to compare fingerprints.
5. Keys registered to the account, using `gh ssh-key list` when available and comparing fingerprints.

Do not assume that SSH authentication grants write access to a particular repository. `ssh -T git@github.com` identifies the GitHub account, but target repository permissions must be checked separately. Use available repository permission metadata, or rely on the requested push result.

For an authentication check, prefer:

```bash
ssh -T -o BatchMode=yes git@github.com
```

GitHub does not provide shell access, so a successful `Hi <account>!` response can exit with status 1. Read the response text before deciding whether authentication failed. If multiple keys cause `Too many authentication failures`, retry with the intended identity and `IdentitiesOnly=yes`.

Do not bypass a host-key warning. Verify a changed host fingerprint before reconnecting. For a first connection, retain normal OpenSSH host-key checking.

## Use an existing identity

If the configured remote uses HTTPS and SSH works, derive the SSH repository URL from the verified repository owner and name. Prefer a one-time push:

```bash
git push git@github.com:OWNER/REPO.git HEAD:BRANCH
```

This does not change the saved remote or set an upstream. If an upstream is needed, explain the repository-level change and ask before updating it. Never change global Git configuration for a one-time upload.

For a user-specified key file, use that path only for the authentication command. Do not copy it into the workspace. A deploy key may be read-only, so successful authentication alone does not prove write access.

If `gh ssh-key list` shows that a local public key is already registered but it is not loaded, add that existing key to the agent and retest. A `Key is already in use` response means the key belongs to an account already. Identify the account with `ssh -T` and do not try to register it again.

## Add or create a key only with confirmation

If no existing identity works, explain the account change and ask before registering an existing public key. Use the `.pub` file only. Ask separately before generating a new key. Do not overwrite existing files, and let `ssh-keygen` prompt for a passphrase rather than placing one in a command or file.

Never remove or replace an existing account key as a troubleshooting shortcut.

## HTTPS credential fallback

Use HTTPS only when SSH is unavailable, the repository requires HTTPS, or the user chooses it. Reuse an already configured Git credential helper or `gh` authentication when appropriate. Do not create a token or broaden its permissions without the user's confirmation. If a token is needed, request the narrowest scope that supports the task and keep it out of output, command arguments, URLs, and repository files.

## Verify the push

After the push, compare the local commit with the remote branch:

```bash
git rev-parse HEAD
git ls-remote --heads git@github.com:OWNER/REPO.git refs/heads/BRANCH
```

The remote hash should match the intended local commit. If the user requested a different commit, compare against that commit instead of `HEAD`. A successful command alone is not proof that the intended branch contains the intended commit.

Report the authentication method, GitHub account when verified, public-key fingerprint when SSH was used, branch, commit, and remote verification result. Never include private-key contents or token values. If the remote result cannot be checked, say so clearly.
