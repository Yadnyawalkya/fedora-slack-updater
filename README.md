# fedora-slack-updater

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

| Method | Problem |
|---|---|
| Manual RPM download from slack.com | Genuinely Slack's bits, but a one-shot file: nothing checks for or installs updates, and Slack's Electron auto-updater does not reliably update RPM installs on Linux. You end up running a stale client with your workspace tokens in it. |
| Packagecloud DNF repo | The "official-ish" continuous-update channel some guides point to, run by a real, reputable hosting company — but still a third party in the trust chain. Popular setup guides make that bet worse by configuring it with `gpgcheck=0` (no signature verification at all), and the repo still files packages under the ancient `fedora/21` distro bucket, so `$releasever`-based repo files silently resolve to an empty repo on modern Fedora. |
| Flatpak / Snap | Sandboxed, but a third-party repackaging channel with known Slack feature breakage (screen sharing, some SSO flows). |

`slack-update` is a **more secure hack** for that gap: it keeps the
convenience of continuous updates while requiring **three independent
sources to agree** before anything is installed — so no single third
party, including Packagecloud, is ever fully trusted with executable
bytes.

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
slack-update --force    # install without the packagecloud cross-check,
                        # or allow a downgrade (trusts slack.com only)
```

The script **fails closed**: it refuses to install if the cross-check
cannot be completed for *any* reason — metadata unreachable, invalid
signature, the advertised file missing from signed metadata, a version
mismatch between slack.com and Packagecloud, an advertised version older
than what's installed (downgrade), or a sha1 mismatch between the CDN
download and the signed checksum. `--force` overrides all of those and
installs on slack.com + slack-edge.com trust alone — equivalent to a
manual download. It exists because Packagecloud occasionally lags behind
Slack's website by a day or two.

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
