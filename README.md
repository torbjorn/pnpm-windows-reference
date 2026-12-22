# pnpm on Windows without admin

A small Vite project for checking that pnpm works for a normal user on a
Windows machine where unsigned executables in user folders are blocked
(AppLocker, for example).

## Run

Needs Git and [Node.js](https://nodejs.org) 22.13 or later, with Node installed
under `C:\Program Files`. Use a normal PowerShell window, not an admin one.

**1. Install pnpm** (once per user):

```powershell
npm.cmd install -g pnpm@11.29.1
```

**2. Check that it is found:**

```powershell
pnpm.cmd --version
```

If `pnpm.cmd` is not recognized, npm's folder is missing from the PATH. The first
line adds it permanently for the user, the second for the open window:

```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";$env:APPDATA\npm", "User")
$env:Path += ";$env:APPDATA\npm"
```

Restart VS Code and other open terminals afterwards.

**3. Run the project:**

```powershell
git clone https://github.com/torbjorn/pnpm-windows-reference.git
cd pnpm-windows-reference
pnpm.cmd install
pnpm.cmd run build
pnpm.cmd run dev
```

Open <http://localhost:5173>. It works when the page says
"pnpm and Vite work on this machine".

Write `pnpm.cmd` rather than `pnpm` in PowerShell: the plain name picks
`pnpm.ps1`, which the default execution policy stops.

## Why these choices

- **pnpm 11** is JavaScript run by the signed `node.exe`. pnpm 12 is a separate,
  unsigned `pnpm.exe`, which is blocked unless it is installed in an allowed
  folder such as `C:\Program Files`.
- **`pmOnFail: ignore`** in `pnpm-workspace.yaml` keeps pnpm from downloading and
  starting another version than the installed one.
- **Vite 8** needs no `esbuild.exe`. Vite 7 does, and it is unsigned. A Vite 7
  project can use `esbuild-wasm` instead, in `pnpm-workspace.yaml`:

  ```yaml
  overrides:
    esbuild: npm:esbuild-wasm@^0.27.0
  ```

## If it fails

"Blocked by group policy" or `spawn UNKNOWN` means an executable was stopped.
With AppLocker, this shows which one:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-AppLocker/EXE and DLL'; Id=8004} -MaxEvents 5 |
  Format-List TimeCreated, Message
```

## Limits

- Rules differ between organisations. If scripts or DLLs are also restricted,
  the `.cmd` launchers or Vite's native modules can be blocked.
- Only Vite is covered. Other tools may bring executables of their own.
