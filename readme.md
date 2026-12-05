# VioletClicker

**Modern C# + Lua desktop macro & automation tool inspired by Clickermann.**

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-7c3aed?style=flat-square)
![Runtime](https://img.shields.io/badge/.NET-8.0%20Desktop-512bd4?style=flat-square)
![Scripting](https://img.shields.io/badge/scripting-Lua%20%2B%20Clickermann-8b5cf6?style=flat-square)
![Language](https://img.shields.io/badge/UI%20language-EN%20%7C%20RU-6d28d9?style=flat-square)
![Release](https://img.shields.io/badge/release-v1.0-a855f7?style=flat-square)

<p align="center">
  <img width="415" height="304" alt="Preview" src="https://github.com/user-attachments/assets/f489d765-68ee-464c-bcb2-708eaea2b178" />
  <img width="413" height="306" alt="Preview_eng" src="https://github.com/user-attachments/assets/fe1d66ed-f539-4d52-9355-bdf84c0ea46c" />
</p>

---

## About

**VioletClicker** is a lightweight automation tool built with **C# (.NET 8)** and **Lua**, created as a tribute to the legendary **Clickermann** by Johnny Challenger ([crapware.aidf.org](https://crapware.aidf.org/)).

Clickermann had some of the cleanest, most intuitive macro syntax ever designed, but its development stalled back in 2018. To keep that workflow alive on modern systems without legacy workarounds, I vibe-coded this spiritual successor together with AI — preserving familiar scripting logic while adding native window binding, a modern dark UI, and neural network computer vision.

## Features

* **Hybrid Scripting Engine** — Write scripts in classic **Clickermann-style syntax**, pure **Lua**, or mix both seamlessly inside the same script.
* **AI & Computer Vision** — Run **ONNX / DirectML** models (such as **YOLO**) for real-time object detection alongside classic pixel checks and `if_picture_in` image search.
* **Window Binding** — Attach execution to a specific target window and automate actions in the background without hijacking your cursor.
* **Multi-Language UI** — Full interface localization with instant switching between **English** and **Russian**.
* **Fast & Lightweight** — ~33 MB RAM footprint, high-speed input execution (300+ CPS), and a compact frameless dark interface with transparent editor mode.
* **Extensible Plugin SDK** — Modular core architecture with a dedicated SDK for building custom input providers and commands.

## Syntax Example

```lua
-- Mix Clickermann-style commands with standard Lua logic
for i = 1, 10 do
    if_picture_in(0, 0, 1920, 1080, "target.png", function(x, y)
        lclick(x, y)
        waitms(150)
    end)
end
```

## Getting Started

1. Install **[.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)** if you don't have it already.
2. Download the latest `VioletClicker.exe` from the **[Releases](../../releases)** tab.
3. Run the executable — no installation required.

## Verification

* **VirusTotal:** [1/65](https://www.virustotal.com/gui/file/adc81360af5de7f56dad2ab56d854669ddb6e8ac69c85bdf9c00117490d366c2/details) *(single generic ML heuristic due to unsigned input simulation)*
* **SHA-256 (`v1.0`):** `adc81360af5de7f56dad2ab56d854669ddb6e8ac69c85bdf9c00117490d366c2`

## Contact

Found a bug or have an idea? Reach out on Telegram: **[@konctantaa](https://t.me/konctantaa)**
