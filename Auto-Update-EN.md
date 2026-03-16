# Auto Update

Mesh2PNG automatically checks for new versions every time the Unity Editor starts.

---

## Update banner

The status is displayed at the top of the `Tools → Mesh2PNG` window:

| State | Banner |
|---|---|
| Checking | `Checking for updates…` |
| Up to date | `Mesh2PNG vX.X.X — up to date ✓` (hides after 5 s) |
| Update available | `Update available: vX.X.X → vX.X.X` + **Install** button |
| Network error | `Update check failed: <reason>` |

---

## Manual check

The **↻** button in the top-right corner of the toolbar triggers a manual check.

---

## Installing an update

When a new version is available, click **Install** — the package updates automatically:

- Installed via **Git URL**: updated through Unity Package Manager (`Client.Add`)
- Installed as **Embedded**: updated via `git pull`

During installation the button is disabled and the banner shows `Installing update…`.

---

## Version source

The version is checked against the `package.json` file in the `main` branch of the repository:
```
https://raw.githubusercontent.com/M-A-L-bl-LLl/Mesh2PNG/main/package.json
```
