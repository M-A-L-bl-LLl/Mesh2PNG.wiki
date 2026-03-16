# Installation

## Через Git URL (рекомендуется)

1. Открой **Unity Editor**
2. Перейди в `Window → Package Manager`
3. Нажми **+** → **Add package from git URL**
4. Вставь:

```
https://github.com/M-A-L-bl-LLl/Mesh2PNG.git
```

5. Нажми **Add**

После установки инструмент доступен через `Tools → Mesh2PNG`.

---

## Вручную

Скопируй папку пакета в `Packages/` своего проекта и добавь запись в `Packages/manifest.json`:

```json
{
  "dependencies": {
    "com.mesh2png": "file:Mesh2PNG"
  }
}
```

---

## Обновление

Если пакет установлен через Git URL, в окне `Tools → Mesh2PNG` появится баннер при наличии новой версии. Нажми **Install** для обновления одной кнопкой.

Также можно нажать **↻** в тулбаре окна для ручной проверки обновлений.
