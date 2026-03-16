# Installation

## Via Git URL (recommended)

1. Open **Unity Editor**
2. Go to `Window → Package Manager`
3. Click **+** → **Add package from git URL**
4. Paste:

```
https://github.com/M-A-L-bl-LLl/Mesh2PNG.git
```

5. Click **Add**

After installation the tool is available via `Tools → Mesh2PNG`.

---

## Manual

Copy the package folder into your project's `Packages/` directory and add an entry to `Packages/manifest.json`:

```json
{
  "dependencies": {
    "com.mesh2png": "file:Mesh2PNG"
  }
}
```

---

## Updating

If the package is installed via Git URL, an update banner will appear in the `Tools → Mesh2PNG` window whenever a new version is available. Click **Install** to update with one click.

You can also click **↻** in the window toolbar to manually check for updates.
