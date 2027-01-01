# Uproot

Uninstalls Windows programs and clears what they leave behind.

![The list of programs, with how much space they take](docs/programs.png)

![What a program left behind, ticked and ready to remove](docs/leftovers.png)

There is a light look too:

![The list of programs in the light look](docs/light.png)

- **Programs** runs a program's own uninstaller, then looks for leftover files,
  registry keys, shortcuts, startup entries, services, scheduled tasks, firewall
  rules and PATH entries.
- **Force remove** skips the program's own uninstaller, for when it is broken.
- **Already removed** lists entries for programs that are no longer on the PC,
  and clears them.
- **Backups** holds everything that was removed. *Undo* puts it back. *Delete*
  is what frees the disk space.

## Running it

Download one of these from the
[latest release](https://github.com/xrouk/uproot/releases/latest):

- `Uproot-Setup.exe` installs it, with a Start menu entry and an uninstaller.
- `Uproot.exe` runs as it is, without installing.

Both need 64-bit Windows 10 or 11 and nothing else, not even a graphics driver.
They are not code-signed, so Windows may warn about an unknown publisher.

Open Uproot and accept the administrator prompt. If you decline, or start it with
`--look`, it only shows things. If its window looks wrong, `--software` draws it
without the graphics card.

**Settings** has the appearance, whether sure finds are ticked for you, and
whether old backups are deleted automatically (never, unless you say so). Your
choices are kept in `%APPDATA%\Uproot\settings.json`.

**About** has *Check for updates*. It asks GitHub for the newest version only when
you click it. If there is one, Uproot downloads its setup, checks that it is signed
with the key below, then closes, installs it and opens again. The `Uproot.exe` that
runs without installing opens the setup for you to click through instead.

### Check your download (optional)

Releases are signed with [Minisign](https://jedisct1.github.io/minisign/), so you
can check that your download came from me and wasn't changed. Download the
`.minisig` file with the same name next to it, then run this in the same folder
(or the same with `Uproot.exe`):

```powershell
minisign -Vm Uproot-Setup.exe -P RWQ9bjPMRHW04jNxwyYVgj0fC3pnvl5ZGeBQsmjgCikin5GqRhwuuZo3
```

It should say `Signature and comment signature verified`. The same public key is
in [minisign.pub](minisign.pub).

## How it decides

Something is ticked for you only if it points into the program's own folder, or
carries a name that no other installed program shares. Weaker matches are listed
under *Check these yourself*, unticked. Folders another program still uses are
left out.

A fixed list holds what may never be removed, such as Windows' own folders and
shared registry keys. Both the scan and the removal check it.

Backups are in `C:\ProgramData\Uproot\Backups`, and in `Uproot Backups` on any
other drive files were removed from. Only administrators can open them.

## Not covered

Microsoft Store apps, watching an installation as it happens, and creating
System Restore points.

## License

Uproot is free to download and use, but it is not open source: the source code is not published, and all rights are reserved.

Made by Rouk using Claude.
