<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <img alt="Ahmet Deniz YILMAZ — Embedded Software Developer &amp; AI Engineer" src="assets/header-light.svg" width="100%" />
</picture>

<br/><br/>

<p>
  <a href="https://ady.com.tr"><img alt="Website" src="https://img.shields.io/badge/ady.com.tr-website-1f2328?style=flat-square" /></a>
  <a href="https://github.com/ahmetdenizyilmaz/tesaworks"><img alt="TesaWorks" src="https://img.shields.io/badge/TesaWorks-Multi--Agent%20Workspace-4C6EF5?style=flat-square" /></a>
  <a href="https://github.com/ahmetdenizyilmaz/CTG"><img alt="CTG" src="https://img.shields.io/badge/CTG-Rust%20DSP%20DAW-E8B04B?style=flat-square" /></a>
  <a href="https://github.com/ahmetdenizyilmaz/PixelForge"><img alt="PixelForge" src="https://img.shields.io/badge/PixelForge-WebGL%202%20%2B%20Numba-3FB950?style=flat-square" /></a>
  <a href="https://github.com/ahmetdenizyilmaz/midas-mcp"><img alt="midas-mcp" src="https://img.shields.io/badge/midas--mcp-9%20%E2%98%85-6B7391?style=flat-square" /></a>
</p>

<p>
  Embedded software developer and AI engineer building low-level hardware/firmware systems,<br/>
  multi-agent desktop workspaces, MCP servers, and real-time DSP/graphics engines.
</p>

</div>

---

### Flagship Projects (2026)

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ahmetdenizyilmaz/tesaworks"><strong>TesaWorks</strong></a> &nbsp;<sub><code>Nov 2026</code></sub><br/><br/>
      Native Windows mosaic workspace for AI coding agents, terminals, and apps. Run Claude Code, Codex, OpenCode, Antigravity, cloud APIs, and local models side by side with inter-agent panel messaging.<br/><br/>
      <code>Rust</code> <code>Tauri 2</code> <code>React 19</code> <code>TypeScript</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ahmetdenizyilmaz/CTG"><strong>CTG</strong></a> &nbsp;<sub><code>Nov 2026</code></sub><br/><br/>
      Native real-time DSP audio workstation and MCP server for humans and AI agents, featuring 253 built-in instruments (PolyBLEP/TPT filters, stereo delay, FM &amp; physical models), Song Lab, Piano Roll, and headless CLI composition.<br/><br/>
      <code>Rust</code> <code>Svelte</code> <code>Tauri</code> <code>DSP</code> <code>MCP</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ahmetdenizyilmaz/PixelForge"><strong>PixelForge</strong></a> &nbsp;<sub><code>Oct 2026</code></sub><br/><br/>
      Hybrid edge-aware pixel art workstation running at 60 FPS in WebGL 2 and 160+ FPS on a 32-thread Numba Python core, with OKLab-BGM palette discovery, 20 dithering modes, tilemap exporters, and a 15-tool MCP server.<br/><br/>
      <code>WebGL 2</code> <code>Python</code> <code>Numba</code> <code>JavaScript</code> <code>MCP</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ahmetdenizyilmaz/desktop-control-mcp"><strong>desktop-control-mcp</strong></a> &nbsp;<sub><code>Oct 2026</code></sub><br/><br/>
      DPI-aware Windows desktop automation MCP &amp; HTTP server powered by Microsoft OmniParser v2 (YOLO + Florence-2 + EasyOCR) for semantic UI detection, live cursor capture, and mouse/keyboard dispatch.<br/><br/>
      <code>Python</code> <code>OmniParser v2</code> <code>Win32</code> <code>MCP</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ahmetdenizyilmaz/midas-mcp"><strong>midas-mcp</strong></a> &nbsp;<sub><code>Aug 2026 · 9 ★</code></sub><br/><br/>
      Model Context Protocol server for Midas brokerage (BIST &amp; US markets) driving authenticated browser GraphQL calls via Playwright for live portfolio tracking, quotes, and order execution.<br/><br/>
      <code>TypeScript</code> <code>Playwright</code> <code>GraphQL</code> <code>MCP</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ahmetdenizyilmaz/claude-usage-display"><strong>claude-usage-display</strong></a> &nbsp;<sub><code>May 2026</code></sub><br/><br/>
      Hardware-meets-AI desk telemetry: custom ESP8266 firmware for the GeekMagic SmallTV Ultra paired with a Windows PTY poller displaying live Claude Code 5-hour and weekly usage gauges.<br/><br/>
      <code>C++</code> <code>ESP8266</code> <code>Firmware</code> <code>Win32 PTY</code>
    </td>
  </tr>
</table>

---

### Recent Releases &amp; Utilities (2026)

| Project | Updated | Summary | Stack |
| :--- | :---: | :--- | :--- |
| [`LLM_Queue`](https://github.com/ahmetdenizyilmaz/LLM_Queue) | `Nov 2026` | Local-only browser extension that queues and auto-dispatches follow-up prompt chains across 13+ AI platforms (ChatGPT, Claude, Gemini, Perplexity, DeepSeek, Grok, Open WebUI) | `TypeScript · Chrome Extension` |
| [`gcm-account-picker`](https://github.com/ahmetdenizyilmaz/gcm-account-picker) | `Jul 2026` | Git Credential Manager wrapper showing which app/repo triggered GitHub auth and persisting per-repo account bindings | `PowerShell · Git` |
| [`claude-usage-alarm`](https://github.com/ahmetdenizyilmaz/claude-usage-alarm) | `Apr 2026` | MCP server tracking Claude Code token usage across sessions with configurable threshold alarms | `TypeScript · MCP` |
| [`Machine-Learning-Vibration-Fault-Detection`](https://github.com/ahmetdenizyilmaz/Machine-Learning-Vibration-Fault-Detection) | `Feb 2026` | ML predictive fault-detection pipeline trained on vibration sensor features | `Python · Signal ML` |

---

### Core Stack

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <strong>Embedded &amp; Hardware</strong><br/><br/>
      <code>C</code> <code>C++</code> <code>Rust</code><br/>
      <code>ESP-IDF</code> <code>ESP8266</code><br/>
      <code>Verilog</code> <code>VHDL</code> <code>CMOS IC</code><br/>
      <code>Real-Time DSP</code> <code>Sensors</code>
    </td>
    <td width="33%" valign="top">
      <strong>AI &amp; Agent Systems</strong><br/><br/>
      <code>Python</code> <code>MCP</code> <code>LLM Agents</code><br/>
      <code>OmniParser v2</code> <code>YOLO</code> <code>Florence-2</code><br/>
      <code>Playwright</code> <code>Edge ML</code><br/>
      <code>Predictive Fault ML</code>
    </td>
    <td width="33%" valign="top">
      <strong>Native Apps &amp; Engines</strong><br/><br/>
      <code>TypeScript</code> <code>JavaScript</code><br/>
      <code>Tauri 2</code> <code>React 19</code> <code>Svelte</code><br/>
      <code>WebGL 2</code> <code>Numba JIT</code><br/>
      <code>Win32 API</code> <code>MATLAB</code>
    </td>
  </tr>
</table>

<details>
<summary>Earlier Embedded, FPGA &amp; Silicon Archive</summary>

- [`FlappyBird-Machine-learning-FPGA`](https://github.com/ahmetdenizyilmaz/FlappyBird-Machine-learning-FPGA) — Self-playing Flappy Bird trained with a genetic algorithm running directly on FPGA (`Verilog · FPGA`)
- [`16bit-Mixed-Adder-IC-design`](https://github.com/ahmetdenizyilmaz/16bit-Mixed-Adder-IC-design) — CMOS 16-bit mixed adder combining an 8-bit full adder and an 8-bit carry-lookahead stage (`CMOS · IC Design`)
- [`Morse-Code-FPGA`](https://github.com/ahmetdenizyilmaz/Morse-Code-FPGA) — Hardware Morse-code-to-ASCII decoder synthesized on FPGA (`VHDL · FPGA`)
- [`MobileColorMeasurementDevice`](https://github.com/ahmetdenizyilmaz/MobileColorMeasurementDevice) — Embedded hardware color sensor with companion Android visualization app (`Embedded · Android`)
- [`OscilloscopeMusicRTPlot`](https://github.com/ahmetdenizyilmaz/OscilloscopeMusicRTPlot) — Real-time XY oscilloscope vector renderer in MATLAB (`MATLAB · Audio DSP`)

</details>
