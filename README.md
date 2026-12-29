# Empire: LupinOne — Lab Walkthrough

![Platform](https://img.shields.io/badge/Platform-VulnHub%20%2F%20HackMyVM-blue?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=flat-square)
![OS](https://img.shields.io/badge/OS-Debian%20Linux%2011-lightgrey?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

> [!NOTE]
> This report documents a step-by-step walkthrough of the **Empire: LupinOne** virtual machine in an isolated local lab environment. Rather than presenting only the final path, it captures the authentic trial-and-error process—including dead ends, filtering adjustments, and troubleshooting pivots encountered along the way.

![Target Machine Banner](screenshots/01-machine-banner.png)

---

## Engagement Summary

| Field | Details |
| :--- | :--- |
| **Machine Name** | Empire: LupinOne |
| **Platform** | VulnHub / HackMyVM (Created by `icex64`) |
| **Difficulty** | Medium |
| **Lab Target IP** | `192.168.65.129` |
| **Objective** | Initial access, lateral transition (`icex64` → `arsene`), and administrative access (`root`) |
| **Time Taken** | 4 hours |
| **Result** | Successful — All lab flags captured |
| **Author** | Jomana Mekheimar |

---

## Table of Contents

- [1. Reconnaissance & Initial Enumeration](#1-reconnaissance--initial-enumeration)
  - [Network & Service Discovery](#network--service-discovery)
  - [Web Discovery: Trial-and-Error Phase](#web-discovery-trial-and-error-phase)
- [2. Cryptanalysis & Initial Access](#2-cryptanalysis--initial-access)
  - [Decoding the Discovered File](#decoding-the-discovered-file)
  - [Passphrase Recovery](#passphrase-recovery)
  - [Troubleshooting Login & Finding the Username](#troubleshooting-login--finding-the-username)
- [3. Lateral Transition (`icex64` → `arsene`)](#3-lateral-transition-icex64--arsene)
  - [Reviewing Permissions](#reviewing-permissions)
  - [Failed Attempts & Dead Ends](#failed-attempts--dead-ends)
  - [Working Approach](#working-approach)
- [4. Administrative Access (`arsene` → `root`)](#4-administrative-access-arsene--root)
- [5. Key Takeaways & Remediation](#5-key-takeaways--remediation)

---

## 1. Reconnaissance & Initial Enumeration

### Network & Service Discovery

The assessment began with a standard service and script scan against the local lab target (`192.168.65.129`):

```bash
# TODO: Paste your initial service scan command from Page 2
```

#### Open Ports Identified

| Port | Protocol | Service | Notes |
| :--- | :--- | :--- | :--- |
| `22` | TCP | OpenSSH 8.4p1 | Standard remote shell access |
| `80` | TCP | Apache httpd 2.4.48 | Contains a `robots.txt` entry referencing `/~myfiles` |

![robots.txt Discovery](screenshots/02-robots-txt.png)

### Web Discovery: Trial-and-Error Phase

Recognizing that the tilde (`~`) prefix commonly indicates user directories on Apache, web content discovery was performed iteratively:

1. **Attempt 1 (Initial Pass — No Results)**
   - Started with a smaller standard directory list.
   ```bash
   # TODO: Paste Attempt 1 command from Page 2
   ```
   - **Outcome:** Yielded no meaningful results.

2. **Attempt 2 (Pivot to Larger List — Success)**
   - Switched to a medium-sized directory list.
   ```bash
   # TODO: Paste Attempt 2 command from Page 2
   ```
   - **Outcome:** Discovered the `/~secret/` directory.

3. **Attempt 3 (Deeper Directory Inspection & Noise Filtering)**
   - Checked inside `/~secret/` across common web extensions (`.txt`, `.html`, `.php`).
   - Initial run produced too many false positives, requiring case-insensitivity and response-size filtering (`331`).
   ```bash
   # TODO: Paste Attempt 3 commands from Page 3
   ```
   - **Outcome:** Nothing immediately useful among standard visible files.

4. **Attempt 4 (Hidden Files Pivot — Hit!)**
   - Adjusted the target pattern to look for dot-prefixed hidden files and filtered out noisy response sizes (`279` and `331`).
   ```bash
   # TODO: Paste Attempt 4 commands from Page 3
   ```
   - **Outcome:** Discovered a hidden text file returning `HTTP 200` (Size: `4689`).

![Hidden File Discovery](screenshots/03-hidden-file-discovery.png)

---

## 2. Cryptanalysis & Initial Access

### Decoding the Discovered File

Retrieving the hidden file returned a large encoded text block. After confirming it was not standard Base64, it was identified as **Base58**.

A short Python script was used to decode the Base58 data into a local file:

```python
# TODO: Paste your Base58 decoding script from Page 4
```

- **Outcome:** The decoded content turned out to be an encrypted OpenSSH private key.

### Passphrase Recovery

1. **Set Key File Permissions & Extract Metadata**
   ```bash
   # TODO: Paste permission setup and extraction commands from Page 4
   ```

2. **Attempt 1 (Too Slow)**
   - Tested against a very large general wordlist.
   ```bash
   # TODO: Paste Attempt 1 command from Page 4
   ```
   - **Outcome:** Execution time was impractical; pivoted to a more targeted list.

3. **Attempt 2 (Pivot — Success)**
   - Switched to a smaller, focused wordlist (`fasttrack.txt`).
   ```bash
   # TODO: Paste Attempt 2 command from Page 5
   ```
   - **Outcome:** Recovered the key passphrase in ~2 seconds.

### Troubleshooting Login & Finding the Username

- Tested several guessed usernames with the private key → All failed.
- Inspected browser page source and developer tools on `/~myfiles/` → Found a playful `404` hint comment, nothing directly usable.
- Reviewed the message inside `/~secret/` → Found the note signed by the correct username: `icex64`.

![Secret Directory Note](screenshots/04-secret-note.png)

```bash
# TODO: Paste your SSH login command from Page 5
```

![Initial Access Shell](screenshots/05-initial-shell.png)

> [!TIP]
> **User Flag (`user.txt`):** `3mp!r3{I_See_That_********************}` *(partially redacted to avoid spoilers)*

![404 Page Hint](screenshots/06-error-404-inspector.png)

---

## 3. Lateral Transition (`icex64` → `arsene`)

### Reviewing Permissions

Checking allowed elevated commands for `icex64` showed permission to run a specific Python script as user `arsene` without a password:

```text
User icex64 may run the following commands on LupinOne:
    (arsene) NOPASSWD: /usr/bin/python3.9 /home/arsene/heist.py
```

Inspecting `/home/arsene/heist.py` revealed that it imports the standard `webbrowser` module:

```python
import webbrowser
print("Its not yet ready to get in action")
webbrowser.open("https://empirecybersecurity.co.mz")
```

Checking permissions on the imported library revealed that `/usr/lib/python3.9/webbrowser.py` was **world-writable** (`-rwxrwxrwx`).

![Permission Enumeration](screenshots/07-sudo-and-permissions.png)

![Note from Arsene](screenshots/08-arsene-note.png)

<details>
<summary><strong>Failed Attempts & Dead Ends (Click to expand)</strong></summary>

Before finding the clean path, several ideas were tested and discarded:
- Tested inline Python execution outside the allowed `sudo` command context.
- Tested path-traversal variations on the script path (rejected by `sudo`).
- Tested appending an incompatible shell snippet to the library file.

</details>

### Working Approach

Because `/home/arsene/heist.py` imports `webbrowser` and `/usr/lib/python3.9/webbrowser.py` had overly permissive write permissions:

1. Opened `/usr/lib/python3.9/webbrowser.py` for editing.
2. Added a Python statement to launch an interactive shell when the module is imported.
3. Ran `/home/arsene/heist.py` under the `arsene` user context using the allowed `sudo` rule.

```bash
# TODO: Paste your commands from Page 8
```

- **Outcome:** Obtained a shell as `arsene` and located `/home/arsene/.secret`.

![Shell as Arsene](screenshots/09-arsene-shell.png)

![Arsene Home Directory and Secret](screenshots/10-arsene-secret.png)

---

## 4. Administrative Access (`arsene` → `root`)

Checking elevated permissions for `arsene` showed passwordless administrative permission on the Python package manager:

```text
User arsene may run the following commands on LupinOne:
    (root) NOPASSWD: /usr/bin/pip
```

![Arsene Sudo Rights](screenshots/11-arsene-sudo.png)

1. **Attempt 1 (Failed):** Running `pip` directly with standard package options did not yield an elevated interactive session.
2. **Attempt 2 (Success):** Created a temporary local package directory containing a custom `setup.py` and invoked it via the permitted `sudo` command.

```bash
# TODO: Paste your final elevation commands from Pages 9–10
```

- **Outcome:** Achieved an administrative shell (`root`), navigated to `/root`, and read `root.txt` to complete the lab.

> [!TIP]
> **Root Flag (`root.txt`):** `3mp!r3{congratulations_************************}` *(partially redacted to avoid spoilers)*

![Root Shell Verification](screenshots/12-root-shell.png)

![Root Directory Navigation](screenshots/13-root-directory.png)

![Final Root Flag](screenshots/14-root-flag.png)

---

## 5. Key Takeaways & Remediation

| Finding | Risk | Recommended Remediation |
| :--- | :--- | :--- |
| **Sensitive Key Exposed in Web Directory** | Storing encoded private keys under a web-accessible directory exposes authentication material even when hidden with a leading dot or non-standard encoding. | Never store private keys in web roots; configure Apache to deny access to hidden dotfiles (`.htaccess` / `FilesMatch`). |
| **Weak Key Passphrase** | A passphrase present in common wordlists can be recovered rapidly offline. | Enforce long, random passphrases or hardware-backed keys for SSH access. |
| **World-Writable System Library** | Setting `777` permissions on `/usr/lib/python3.9/webbrowser.py` allows any local user to modify code executed by other accounts. | Enforce standard root-owned read-only permissions (`644`) across `/usr/lib/`. |
| **Over-Permissive `sudo` Rule on `pip`** | Allowing passwordless execution of package installers as `root` permits arbitrary code execution via package setup scripts. | Follow the principle of least privilege; avoid granting `NOPASSWD` `sudo` access to interpreters or package managers. |

---

*Documented as part of hands-on cybersecurity lab practice in an isolated local virtual environment.*
