[🇷🇺 Русский](Changelog) | 🇬🇧 English

# Changelog

## v1.2.5
- Added debug log of versions when checking for updates
- Automatic re-check after a successful install

## v1.2.4
- Fixed light doubling in Built-in RP
- Simplified lighting architecture: only `_utility.lights` is used

## v1.2.3
- Fixed ambient in Built-in RP (single source — `RenderSettings`)

## v1.2.2
- Fixed ambient doubling in Built-in RP

## v1.2.1
- Fixed lighting in Built-in RP: AddSingleGO lights for URP, `_utility.lights` for Built-in

## v1.2.0
- Fixed installer: Git URL packages update via `Client.Add`, embedded packages via `git pull`

## v1.1.9
- Added dedicated light objects (AddSingleGO) for Built-in RP

## v1.1.8
- Fixed render lighting: `ApplyLighting` is now called after `BeginPreview`

## v1.1.7
- Fixed blocking UI call of `git pull` — moved to a background thread

## v1.1.6
- Fixed update installation via button (cmd.exe used to locate git in PATH)

## v1.1.5 — First public release
- Capture 3D objects as transparent PNG
- Live preview with rotation and zoom
- Multiple objects with individual settings
- Hierarchy panel with visibility controls
- Two light sources
- Automatic update check with one-click install
- URP and Built-in RP support
