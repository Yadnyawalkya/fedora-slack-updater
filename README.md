# slack-verified-update

Keep the Slack desktop client on Linux up to date — with the bits coming
**only from Slack's own CDN**, and every release **cross-verified against
independently GPG-signed metadata** before anything is installed.

```
Installed         : 4.53.292-0.1.el8
slack.com latest  : 4.53.292  (slack-4.53.292-0.1.el8.x86_64.rpm)
packagecloud      : 4.53.292 (signed metadata, cross-check source)
Up to date, nothing to do.
```

## Why this exists

Slack has **no official support for Fedora**. There is no Slack in Fedora's
own repos, and Slack's official Linux support covers Ubuntu (deb) and
RHEL/CentOS (rpm) — Fedora users are left to improvise. Every available
option has a real drawback:

- **Flatpak / Snap** — third-party repackaging, plus well-known Slack
  breakage under sandboxing (screen sharing, some SSO flows).
- **Official RPM from slack.com** — genuinely Slack's bits, but the website
  download is a one-shot file: nothing checks for or installs updates, and
  Slack's Electron auto-updater does not reliably update RPM installs on
  Linux. You end up running a stale client with your workspace tokens in it.
- **Packagecloud DNF repo** — the "official-ish" continuous-update channel
  some guides point to, and it *is* run by a real, reputable hosting
  company. But it's still a third party in the trust chain: you're betting
  that their infrastructure and signing key stay uncompromised forever,
  and the popular setup guides make that bet worse by configuring the
  repo with `gpgcheck=0`.

`slack-update` is a **more secure hack** for that gap: it keeps the
convenience of continuous updates while requiring **three independent
sources to agree** before anything is installed — so no single third
party, including Packagecloud, is ever fully trusted with executable
bytes.

Concretely, the alternatives compare like this:

| Method | Problem |
|---|---|
| Packagecloud DNF repo | Widely-circulated guides configure it with `gpgcheck=0` — no signature verification at all. The repo also still files packages under the ancient `fedora/21` distro bucket, so `$releasever`-based repo files silently resolve to an empty repo on modern Fedora. |
| Manual RPM download | You get the bits straight from Slack's CDN, but you must notice and install every update by hand — and stale Slack clients on work machines are a real security problem. |
| Flatpak | Sandboxed, but a third-party channel with known Slack feature breakage (screen sharing, some SSO flows). |

`slack-update` combines the trust of the manual download with the
convenience of a repo:

1. **Version discovery** — reads the latest version and download URL from
   Slack's own [instructions page](https://slack.com/downloads/instructions/linux)
   (served over HTTPS, link embedded server-side).
2. **Independent checksum oracle** — fetches Packagecloud's repo metadata
   (`repomd.xml` + detached signature), verifies it with `gpgv` against the
   Packagecloud key, and additionally **pins the signing subkey**
   (`C6ABDCF64DB9A0B2`): a valid signature from any *other* key is rejected.
3. **Download** — the RPM is fetched **only from `downloads.slack-edge.com`**.
   Packagecloud serves zero executable bytes.
4. **Verify** — the downloaded RPM's sha1 must match the checksum recorded in
   the *signed* metadata. Mismatch = loud abort, nothing installed.
5. **Install** — `dnf install`, which transparently upgrades an existing
   older install in one transaction.

For an update to be installed, **three independent sources must agree**:
Slack's web page, Slack's CDN bits, and Packagecloud's signed metadata.
Compromise of any single party is not enough.

## Requirements

- Fedora / RHEL / CentOS Stream / Rocky / AlmaLinux (x86_64, RPM-based)
- `bash`, `curl`, `python3`, `gpg` (gnupg2), `dnf`, `rpm`

## Install

```bash
git clone <this repo>
cd slack-verified-update
install -Dm755 slack-update ~/.local/bin/slack-update   # or /usr/local/bin
```

Make sure `~/.local/bin` is on your `PATH`.

## Usage

```bash
slack-update --check    # report installed vs latest, change nothing
slack-update            # download, verify, install/upgrade
slack-update --force    # proceed even if packagecloud metadata lags
                        # behind slack.com (trusts slack.com only)
```

`--force` exists because Packagecloud occasionally lags behind Slack's
website by a day or two. Without it, the script refuses to install on a
version mismatch; with it, you accept manual-download-level trust for that
one release.

### Automatic weekly updates

```bash
sudo tee /etc/cron.weekly/slack-update <<'EOF'
#!/bin/sh
exec /home/YOU/.local/bin/slack-update >> /var/log/slack-update.log 2>&1
EOF
sudo chmod +x /etc/cron.weekly/slack-update
```

(Note: unattended runs need passwordless sudo for `dnf install`, or use a
systemd timer with appropriate polkit rules. Running `slack-update`
manually is perfectly fine too — `--check` makes it a two-second habit.)

## What this does *not* protect against

Honest threat-model notes:

- If **Slack itself** ships a malicious build, this installs it — no
  install method available to you prevents that. The Slack desktop client
  is proprietary and loads web content at runtime regardless.
- The pinned Packagecloud key was anchored via HTTPS from `packagecloud.io`.
  A compromise of Packagecloud's infrastructure *plus* their signing key
  could push signed-but-tampered metadata; the sha1 cross-check would then
  fail against Slack's CDN bits unless Slack's CDN is also compromised.
- The RPM's own embedded OpenPGP signature (Slack's key `2853479C5FE4F798`)
  is not verified, because Slack does not publish that key anywhere
  fetchable. The signed-metadata checksum covers the same integrity goal.

## How the verification chain works

```
slack.com/instructions page ──(HTTPS)──> latest version + CDN URL
                                              │
                                              ▼
downloads.slack-edge.com ──(HTTPS)──> RPM bytes
                                              │
packagecloud repomd.xml.asc ─(gpgv, key pinned)──> signed sha1
                                              │
                       sha1(RPM bytes) == signed sha1 ?
                              │                    │
                             yes                  no ──> ABORT
                              │
                       dnf install
```

## Limitations

- x86_64 only (that's all Slack publishes for RPM).
- Slack ships `el8`-tagged builds; they work on Fedora and EL derivatives.
- If Slack changes their download page layout, the scraper needs a
  one-line fix. Keep the repo forked so you can patch it.

## License

MIT — see [LICENSE](LICENSE).
