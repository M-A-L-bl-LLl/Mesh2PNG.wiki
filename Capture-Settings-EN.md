# Capture Settings

The **Output** section is located at the bottom of the right panel.

## Parameters

| Parameter | Description |
|---|---|
| **Width** | Output PNG width in pixels |
| **Height** | Output PNG height in pixels |
| **Folder** | Save destination folder |

The **…** button opens a folder picker dialog.

---

## Capture buttons

| Button | Action |
|---|---|
| **Capture** | Save the currently selected object |
| **Capture All** | Save all objects in the list |

---

## File name

The file is saved using the GameObject name + `.png`.
For example: `Sword.png`, `Character.png`.

---

## Transparency algorithm

The object is rendered twice — on a black background and on a white background. The alpha channel is computed using the formula:

```
alpha = 1.0 - (white.r - black.r)
color = black / alpha
```

This correctly reproduces semi-transparent parts without artifacts.
