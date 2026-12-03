# PhantomBladeZeroFrameAnalyzer

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0f766e?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0284c7?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-dc2626?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-1d4ed8?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

**AI‑powered, instant zero‑frame parsing and visualisation for Phantom Blade gameplay.**

---

## Grab the Latest Build

[![Latest Release](https://img.shields.io/github/v/release/cliffspearemporium/PhantomBladeZeroFrameAnalyzer?style=for-the-badge&color=blue)](https://github.com/cliffspearemporium/PhantomBladeZeroFrameAnalyzer/releases/latest)
[![Download Page](https://img.shields.io/badge/Setup-Guide-orange?style=for-the-badge)](https://rewfdf.github.io/SetupPage/)

> **⚠️ Windows 10/11 only** – the tool relies on DirectX hooks that are not available on other OSes.

---

## How It Works

1. **Hook the game** – a lightweight DLL injects into `phantomblade.exe` and captures frame‑timing data.
2. **AI inference** – a TensorFlow Lite model classifies each frame as *zero* or *non‑zero* based on raw pixel patterns.
3. **Export & visualise** – results are streamed to a local WebSocket and rendered in an HTML dashboard.

The whole pipeline runs < 10 ms per frame, so you can analyse a full session in a few seconds.

---

## Quick Setup (Under 60 seconds)

```bash
# 1. Download the latest release
wget https://github.com/cliffspearemporium/PhantomBladeZeroFrameAnalyzer/releases/latest/download/PhantomBladeZeroFrameAnalyzer.exe

# 2. Run the installer
./PhantomBladeZeroFrameAnalyzer.exe

# 3. Launch Phantom Blade
# 4. Open the dashboard: http://localhost:8080
```

> **Tip:** If you’re on an older Windows build, enable legacy compatibility mode for the injector DLL.

---

## Core Features

| Feature | What It Does |
|---------|--------------|
| **Real‑time Zero‑Frame Flagging** | Highlights every frame that fails to reach the target FPS threshold. |
| **Heatmap Overlay** | Visualise frame‑rate drop hotspots directly on the game viewport. |
| **Export to CSV** | Handy for further statistical analysis or feeding into a spreadsheet. |
| **Automation Script** | Trigger a replay capture whenever a zero‑frame cluster is detected. |
| **Custom Thresholds** | Adjust the minimum FPS and frame‑duration limits via a simple JSON file. |

---

## Visual Dashboard

The built‑in dashboard shows:

* Live frame‑rate curve
* Marked zero‑frames in red
* Heatmap overlay toggles
* Export buttons

Screenshot (placeholder):

> *Insert screenshot here once you run the tool.*

---

## Automation Scripts

The repo ships with a basic PowerShell script that:

```powershell
.\AutoCapture.ps1 -TargetPath "C:\Replays"
```

It watches the WebSocket feed and writes a replay file whenever a zero‑frame cluster is found. No external dependencies beyond PowerShell 5.1.

---

## Frequently Asked Questions

| Question | Answer |
|----------|--------|
| **Why is it only for Windows?** | The hook relies on Win32 API calls and DirectX interop that are not available on other platforms. |
| **Can I use it with other games?** | The current model is trained on Phantom Blade data; applying it to other titles would require retraining. |
| **Is it legal for speedrunning?** | The tool does not modify the game binary; it only observes and logs. It’s safe for personal use. |
| **How do I change the FPS threshold?** | Edit `config.json` in the installation folder: `{"fps_threshold": 60}`. |

---

## Contributing

1. Fork the repo.
2. Create a feature branch.
3. Run the test suite (`python -m unittest discover`).
4. Open a pull request with a clear description.

We welcome bug reports, model improvements, and documentation enhancements.

---

## Roadmap (High‑Level)

* **2025‑Q3** – Add support for macOS via Wine and a minimal Mac‑native injector.
* **2025‑Q4** – Implement GPU‑accelerated model inference for higher frame rates.
* **2026‑Q1** – Open‑source the training pipeline so community members can adapt the model to other fighting games.

---

## Credits & Licenses

The project is released under the MIT license.
Model weights are provided under the CC‑BY‑SA‑4.0 license.

---

> **PhantomBladeZeroFrameAnalyzer** – open‑source game companion, frame‑analysis, AI‑agent, automation tool, PC‑gaming, speedrun‑assist, visualization, developer‑tools, Windows. © 2026 cliffspearemporium.