# Troubleshooting

Use these targeted fixes.

## 1) Network or sandbox blocks during install

Symptoms:

- `npm ERR! ENOTFOUND registry.npmjs.org`
- package download timeout/fetch failure

Fix:

- Rerun the same install/scaffold command with approval/escalation enabled.
- Keep command identical except for permissions.

## 2) Node missing or too old

Symptoms:

- `node: command not found`
- unsupported engine warnings/errors

Fix:

- Install Node LTS, then re-run the failed command.
- Re-check with `node -v` and `npm -v`.

OS commands:

- macOS: `brew install node`
- Windows (PowerShell): `winget install OpenJS.NodeJS.LTS`
- Linux Debian/Ubuntu: `sudo apt-get update && sudo apt-get install -y nodejs npm`

## 3) Build fails due Google Fonts fetch

Symptoms:

- `next/font` failed to fetch Geist or other Google fonts

Fix:

- Edit `app/layout.js` and remove `next/font/google` imports/usage.
- Keep plain layout with local/system fonts.
- Re-run `npm run build`.

## 4) Port already in use

Symptoms:

- `Port 3000 is in use... using 3001`

Fix:

- Accept fallback port and share actual URL.
- Only kill conflicting process if user asks.

## 5) Existing folder collision

Symptoms:

- target directory already exists and is non-empty

Fix:

- Create in a new folder name (for example `<name>-app`).
- Do not delete user files.

## 6) Windows shell differences

Guidance:

- Prefer PowerShell commands on Windows.
- Use backslashes in displayed paths.
- Still run `npm run dev` from the project directory.

## 7) Dependency install partially completed

Symptoms:

- broken `node_modules`, interrupted install

Fix:

- Retry `npm install`.
- If still broken, remove `node_modules` and lock file only inside the target project, then reinstall.
- Avoid any deletion outside the project folder.
