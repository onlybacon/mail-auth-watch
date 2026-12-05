# mail-auth-watch

A small Linux background script that checks every new email in **Vivaldi Mail** and warns you with a desktop popup when it looks spoofed, like phishing, or carries a dangerous attachment. Emails with dangerous attachments are moved into a quarantine folder automatically.

It's one Python file using only the standard library. There is no browser extension: Vivaldi doesn't let extensions read its mail, so the script reads the `.eml` files Vivaldi saves to disk.

## Why this script exists

I switched to Vivaldi's built-in mail client and noticed it doesn't warn you about much. Webmail like Gmail shows a red banner when an email fails its sender checks or looks like phishing, but Vivaldi downloads the raw email and shows it like any other. A message pretending to be from your bank, or from a lookalike address, looks perfectly normal.

The information needed to catch most of these is already in every email: your provider stamps its SPF, DKIM and DMARC verdicts into the headers when the message arrives. Vivaldi just doesn't show it. A browser extension can't help either, because Vivaldi doesn't let extensions read its mail. But Vivaldi does save every message as a plain `.eml` file on disk, so a small script watching that folder can read the verdicts and warn you.

ClamAV came next. I already ran it (with Linux Malware Detect) to scan my drives, and ClamAV has good phishing detection, but its phishing and attachment checks only make sense for email. Letting the drive scanner quarantine every password-protected archive, macro document or git pack file on my disk caused false alarms; letting it pull phishing mail out of Vivaldi was too aggressive. So the email-specific checks moved here: phishing gets a warning, and an email with a dangerous attachment is quarantined with a popup telling you why.

The goal was something lightweight (about 0.1 seconds per new email, nothing running when no mail arrives), with no extra Python packages and no AUR, that stays out of the way until something actually looks wrong.

## About this code

- **Written with Claude**, Anthropic's AI assistant, for my own Arch Linux machine, then tested and used there before being shared.
- **Personal details have been removed:** my usernames, email addresses, passwords and API keys are not in these files. Anything that needs your own details (folders, accounts) is a setting you fill in yourself.
- Read the script before running it, as you should with any script from the internet.

## What it checks

**1. Sender authentication (SPF, DKIM, DMARC)**

When an email arrives, your mail provider (Gmail, Outlook, Fastmail and most others) records whether it passed SPF, DKIM and DMARC in an `Authentication-Results` header. The script reads that header and also looks for common spoofing tricks:

| Result | Triggered by | Popup |
| --- | --- | --- |
| **Possibly spoofed** | DMARC failed; SPF failed with no valid DKIM signature; a display name showing a different address (`"service@paypal.com" <x@evil.example>`) | Urgent, stays on screen |
| **Failed some checks** | Signed by a different domain than the sender; DKIM signature broken; replies going to another domain | Normal |
| **OK** / **Unknown** | Everything passed / no header (e.g. your own sent mail) | None, logged only |

**2. ClamAV (optional, recommended)**

If the ClamAV daemon (`clamd`) is running, each new email is also passed to it with `clamdscan --fdpass`, which takes about 0.1 seconds per message. This catches phishing sent from a domain the scammer really owns, which passes SPF, DKIM and DMARC.

| ClamAV finds | What happens | Popup |
| --- | --- | --- |
| Phishing (signatures, phishing links, cloaked or spoofed links) | Reported only | ⚠ Phishing email |
| Risky attachment *type*: Sanesecurity "Foxhole" (e.g. a script inside a 7z), password-protected archives or PDFs, Office macros | **Moved to quarantine** | ⚠ Risky email attachment — quarantined |
| Known malware | **Moved to quarantine** | ⚠ Dangerous email (malware) — quarantined |

If clamd isn't installed or isn't running, the ClamAV part is skipped and the SPF/DKIM/DMARC checks still run.

## Quarantine

A flagged email's `.eml` file is moved to `~/.local/share/mail-quarantine/` with all permissions removed (`000`), so nothing can open it by accident. `index.tsv` in that folder records the time, the quarantined file, where it came from and the signature.

```bash
mail-auth-watch --list-quarantine          # what's in quarantine
mail-auth-watch --restore <quarantined file>   # put an email back where it was
```

A restored email is remembered, so it isn't quarantined again.

**Only the local copy is moved.** The email is still on your mail server, so Vivaldi may show it with its content missing, or download it again later. **Delete the email in Vivaldi as well**; the popup reminds you.

## Requirements

- **Linux** with a desktop that shows notifications (GNOME, KDE, Xfce, …)
- **Vivaldi** with its built-in Mail client turned on
- **Python 3.8 or newer** (standard library only)
- **inotify-tools** (`inotifywait`) to watch the mail folder
- **libnotify** (`notify-send`) for the popups
- **systemd** user services, to run it in the background (optional; you can also start it from your desktop's autostart)
- **Optional: ClamAV** with the `clamd` daemon running, for the phishing, attachment and malware checks
- **Optional: Sanesecurity signatures** for ClamAV (via [fangfrisch](https://github.com/rseichter/fangfrisch) or clamav-unofficial-sigs), needed for the "Foxhole" attachment checks and extra phishing signatures

| Distro | Required | ClamAV (optional) |
| --- | --- | --- |
| Arch | `sudo pacman -S python inotify-tools libnotify` | `sudo pacman -S clamav` |
| Debian / Ubuntu | `sudo apt install python3 inotify-tools libnotify-bin` | `sudo apt install clamav-daemon` |
| Fedora | `sudo dnf install python3 inotify-tools libnotify` | `sudo dnf install clamd clamav-update` (clamd needs extra setup on Fedora; see its docs) |

## Setup

**1. Install the script and the service**

```bash
install -Dm 755 mail-auth-watch ~/.local/bin/mail-auth-watch
install -Dm 644 mail-auth-watch.service ~/.config/systemd/user/mail-auth-watch.service
```

Make sure `~/.local/bin` is on your `PATH` if you want to run the commands below without the full path.

**2. Check it finds your mail**

By default it reads `~/.config/vivaldi/Default/Mail`. If you use a different Vivaldi profile or the Flatpak, set the folder with `MAIL_AUTH_WATCH_DIR`, both on the command line and in the service file (there's a commented example in it):

```bash
MAIL_AUTH_WATCH_DIR=~/.var/app/com.vivaldi.Vivaldi/config/vivaldi/Default/Mail mail-auth-watch --scan-all --alerts-only
```

**3. Set up ClamAV (optional)**

```bash
# Arch: download the signatures, then start the daemon and the updater
sudo freshclam
sudo systemctl enable --now clamav-daemon clamav-freshclam
# Debian/Ubuntu: the services are clamav-daemon and clamav-freshclam too
```

For the phishing and risky-attachment checks, add these lines to `/etc/clamav/clamd.conf`, then restart clamd (`sudo systemctl restart clamav-daemon`):

```
HeuristicAlerts yes
PhishingSignatures yes
PhishingScanURLs yes
AlertPhishingCloak yes
AlertEncryptedArchive yes
AlertEncryptedDoc yes
AlertOLE2Macros yes
```

These settings apply to **everything** clamd scans, not just email. If other tools on your system use clamd to quarantine files, they will now also flag password-protected archives and Office macros everywhere. See "Using it with maldet" below.

Check clamd answers: `clamdscan --fdpass --version`.

**4. Test on the email you already have**

```bash
mail-auth-watch --scan-all --alerts-only
```

This only reports; nothing is moved. To also quarantine emails with flagged attachments that are already stored:

```bash
mail-auth-watch --scan-all --alerts-only --quarantine
```

**5. Turn it on**

```bash
systemctl --user daemon-reload
systemctl --user enable --now mail-auth-watch
systemctl --user is-active mail-auth-watch     # should print: active
```

It now runs whenever you're logged in to your desktop and checks each new email as Vivaldi saves it.

## Commands

| Command | What it does |
| --- | --- |
| `mail-auth-watch` | Watch for new mail (what the service runs) |
| `mail-auth-watch --check FILE.eml` | Check one email and print the verdict |
| `mail-auth-watch --scan-all` | Check every stored email and print a summary |
| `… --alerts-only` | With `--scan-all`: list only suspicious ones |
| `… --quarantine` | With `--scan-all`: also quarantine flagged attachments |
| `mail-auth-watch --list-quarantine` | Show quarantined emails |
| `mail-auth-watch --restore QFILE` | Put a quarantined email back |
| `… --no-clamav` | Add to any command to skip the ClamAV check |

## Files

| Path | Contents |
| --- | --- |
| `~/.local/bin/mail-auth-watch` | The script |
| `~/.config/systemd/user/mail-auth-watch.service` | Runs it while you're logged in |
| `~/.local/state/mail-auth-watch/log.txt` | Every result, plus quarantines and restores |
| `~/.local/state/mail-auth-watch/seen.txt` | Emails already checked (so each is checked once) |
| `~/.local/share/mail-quarantine/` | Quarantined emails and `index.tsv` |

## Using it with maldet

If you run [Linux Malware Detect (maldet)](https://github.com/rfxn/linux-malware-detect) with ClamAV and real-time monitoring of your mail folder, maldet would quarantine phishing emails too, and the attachment heuristics above would make it quarantine every password-protected archive or macro document on your disk. A good split is to let maldet handle real malware everywhere and leave email-only checks to this script. Add these lines to `/usr/local/maldetect/ignore_sigs` (maldet treats them as regexes), then `sudo systemctl restart maldet`:

```
\{CAV\}.*Phishing\.
\{CAV\}Sanesecurity\.Foxhole\.
\{CAV\}Heuristics\.Encrypted\.
\{CAV\}Heuristics\.OLE2\.ContainsMacros
```

This script asks clamd directly, so maldet's ignore list doesn't affect it.

## Troubleshooting

- **No popups:** check `systemctl --user status mail-auth-watch` and `~/.local/state/mail-auth-watch/log.txt`. Test notifications with `notify-send test`.
- **"mail folder not found":** Vivaldi Mail isn't turned on, or your mail is in another profile; set `MAIL_AUTH_WATCH_DIR`.
- **Results say "ClamAV check skipped":** clamd isn't running (`systemctl status clamav-daemon`) or `clamdscan` isn't installed.
- **A normal shop email keeps being flagged as phishing** (often `Heuristics.Phishing.Email.SpoofedDomain`, caused by tracking links): check the links yourself; this is a ClamAV heuristic, not a verdict.
- **An email was quarantined by mistake:** `mail-auth-watch --list-quarantine`, then `--restore` it.
- **Popups only appear while logged in:** that's by design; it runs as a user service with your desktop session.

## Limitations

- Vivaldi Mail only (it relies on Vivaldi saving each message as an `.eml` file). Other mail clients would need the folder and file pattern changed.
- The SPF/DKIM/DMARC checks trust your provider's `Authentication-Results` header. They can't judge emails your provider didn't stamp.
- Quarantine only moves the local copy; the email stays on the server until you delete it.
- No email alerts: popups only.

## License

GPL-3.0-or-later.
