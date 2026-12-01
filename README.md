# Sanitar

**Finds and removes malware that has dug into Windows — hidden miners, RDP backdoors, antivirus blockers.**

[Русская версия](README.ru.md)

Sanitar does not hunt for viruses by signature. It looks for the ways malware keeps itself alive and protected: scheduled tasks, autostart entries, services, fake system files, a disabled Microsoft Defender, AppLocker and IFEO blocks, the hosts file and RDP Wrapper.

One portable `.exe` for Windows 10/11 x64 — nothing to install.

## Download

**[Sanitar.exe — latest version](https://github.com/Traible/Sanitar-releases/releases/latest/download/Sanitar.exe)**

This link always points to the newest build, so you can bookmark it or send it to colleagues. The SHA-256 of every version is on the [releases page](https://github.com/Traible/Sanitar-releases/releases).

## How to use

1. Download `Sanitar.exe`, ideally to a USB stick: an infected PC may refuse to open websites.
2. Run it and accept the administrator prompt.
3. Choose **Scan and clean** (`Проверить и вылечить`). Sanitar shows what it found before it changes anything.
4. Didn't help? Choose **Collect log for analysis** (`Собрать лог для анализа`) and Sanitar offers to send it to the developer and gives you a short code to pass on; or send the zip yourself. User and computer names are always masked in the log, and nothing is sent without your consent.

Everything removed goes to quarantine (`C:\Sanitar`), every change is written to a journal, and a cleanup can be undone from the menu. A system restore point is created before cleaning.

## Updates

Starting with version 0.1.2, Sanitar checks for a new version when the menu opens and offers **Update to version …** (`Обновить до версии …`). The new file is installed only if it carries the developer's signature, so a changed download cannot be slipped in. Older versions are updated by downloading the file again from the link above.

## Verify the file

```powershell
(Get-FileHash .\Sanitar.exe -Algorithm SHA256).Hash
```

Compare it with the hash in the release notes or in `Sanitar.exe.sha256`.

The file is not code-signed, so SmartScreen may warn about an unknown publisher: **More info** → **Run anyway**.

## Why the release notes are brief

Sanitar is shared here free of charge as a test build for computer repair shops. The release notes say only what matters to the person running it (a new version, whether to update). What Sanitar detects and how is deliberately not published: a detailed list of its checks would help malware authors get around them.

If Sanitar missed something or you have a question, collect a log (**Collect log for analysis**, `Собрать лог для анализа`), send it to the developer when Sanitar offers, and pass the code to whoever gave you the link.

## About

Sanitar does not replace a regular antivirus. The source code is closed; this repository only publishes ready-made builds.
