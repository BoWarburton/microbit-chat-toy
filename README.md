# Microbit Chat Toy

An embodied AI companion using a BBC micro:bit V2 and Raspberry Pi 3 Model B. This is both a teacher exemplar and an evolving high-school computer science curriculum.

**Status:** Planning; hardware and software not yet tested. Roadmap agreed December 4, 2026.

## Architecture

```mermaid
flowchart TD
 U[User] --> M[micro:bit V2: buttons, touch, motion]
 M <-->|USB serial| H[Python host: PC then Pi 3 B]
 U --> MIC[USB microphone]
 MIC --> H
 H <-->|HTTPS over Wi-Fi| AI[Cloud LLM, transcription, TTS]
 H --> S[Powered speaker]
 S --> U
 H --> DB[Optional local SQLite memory]
```

The micro:bit displays expressions and reports events. The host validates model responses, manages state and controls audio and optional actuators. Use Raspberry Pi OS Lite on the Pi 3 B (1 GB RAM), with cloud inference rather than a local modern LLM. No additional computing hardware is needed for v0.1.

## Release roadmap

| Release | Platform | Goal |
|---|---|---|
| v0.1 | PC + micro:bit | Text conversation with physical expressions |
| v0.2 | Pi 3 B + micro:bit | Headless migration |
| v0.3 | Pi 3 B + micro:bit | Push-to-talk voice |
| v0.4 | Pi 3 B + micro:bit | Sensor-driven interactions |
| v0.5 | Pi 3 B + micro:bit | Configurable personality and opt-in memory |
| v0.6 | Pi 3 B + micro:bit | Natural real-time conversation |
| v1.0 | Enclosed toy | Portable companion (internet required for cloud AI) |
| v2.0 | Optional upgraded hardware | Offline AI experiments |

### v0.1 — Text chatbot and expressions
- [ ] Flash MicroPython firmware supporting idle, happy, sad, surprised, thinking and error expressions.
- [ ] Implement newline-delimited USB serial messages; test with a mock host before AI integration.
- [ ] Build Python CLI using PySerial and a cloud LLM API; load API key from environment.
- [ ] Request structured responses containing speech and an allowlisted emotion; validate and fall back to neutral.
- [ ] Maintain conversation history in RAM; handle API errors and disconnected hardware.
- **Acceptance:** Several coherent text exchanges with matching expressions; invalid commands and unplugging do not crash the application.

### v0.2 — Raspberry Pi migration
- [ ] Install supported Raspberry Pi OS Lite; configure Wi-Fi, SSH and Python virtual environment.
- [ ] Install dependencies and configure serial device permissions and port discovery.
- [ ] Set up systemd service with restart behavior and protected environment configuration.
- [ ] Retain CLI or remote diagnostic mode; measure memory, CPU and response latency.
- **Acceptance:** Pi boots headless and runs the application; all v0.1 tests pass; service recovers after restart or temporary network failure.

### v0.3 — Voice
- [ ] Attach USB microphone and powered speaker; test recording and playback.
- [ ] Use button A for push-to-talk; visibly indicate listening.
- [ ] Send bounded recordings to cloud transcription, then LLM, then cloud speech synthesis.
- [ ] Implement listening, thinking, speaking, idle and error states; avoid recording playback.
- **Acceptance:** Ten spoken exchanges; recording stops on release or timeout; audio failures recover gracefully.

### v0.4 — Physical interactions
- [ ] Report logo touch, shake, orientation and button events.
- [ ] Debounce events; implement bounded event queue and priority rules.
- [ ] Add local animations and offline reactions; optional servo experiments with separate suitable power supply.
- **Acceptance:** Each event produces predictable safe behavior; repeated events cannot flood the API or create uncontrolled motion.

### v0.5 — Personality and memory
- [ ] Create configurable character prompts, response length and behavior limits.
- [ ] Add optional SQLite memory with explicit retention, review and reset controls.
- [ ] Bound session history; avoid retaining raw audio by default.
- **Acceptance:** Consistent character; opted-in memory survives restart; reset clears stored conversation data.

### v0.6 — Real-time voice
- [ ] Evaluate streaming voice API and Pi-compatible dependencies.
- [ ] Implement interruption, cancellation and audio buffering; synchronize display with state.
- [ ] Measure turn latency and resource use; retain push-to-talk fallback.
- **Acceptance:** User can interrupt speech and resume without feedback loops or stuck states; Pi remains stable under sustained use.

### v1.0 — Physical toy
- [ ] Design enclosure, audio openings, ventilation and accessible power switch.
- [ ] Measure current draw; choose protected power source with sufficient capacity; implement safe shutdown.
- [ ] Test Wi-Fi reliability, audio intelligibility, thermal behavior and battery runtime.
- [ ] Document assembly, setup, troubleshooting, privacy and limitations.
- **Acceptance:** Starts independently without a PC, recovers from network loss and passes enclosure and power checks. Prototype is not a certified children's product.

### v2.0 — Optional offline experiments
- [ ] Benchmark local speech recognition, synthesis and small models.
- [ ] Compare Pi 3 with available Jetson or newer Pi hardware; measure latency, memory and power.
- [ ] Preserve existing protocol and cloud fallback.
- **Acceptance:** Document measured tradeoffs; upgrade only if offline capabilities justify it.

## Educational track

See [lesson plans](lessons/README.md). Develop lesson outlines alongside implementation, then revise them with actual test results and classroom observations. Each lesson should include objectives, prerequisites, timed activities, student deliverables, individual understanding checks, troubleshooting, and extensions. Drafts are not evidence of successful classroom testing.

## Proposed repository structure

```text
README.md
.gitignore
.env.example
requirements.txt
firmware/   # micro:bit MicroPython
host/       # AI, serial, audio, state, memory
config/     # non-secret personality settings
tests/      # unit, mock integration and hardware checks
docs/       # design decisions, wiring, setup, release notes
assets/     # diagrams, enclosure designs, demo media
lessons/    # versioned lesson outlines and teacher notes
```

## Engineering conventions
- Use VS Code, Git and Python; isolate hardware and AI providers behind replaceable interfaces.
- Never commit API keys, .env files, private transcripts or student information. Set API spending limits and timeouts.
- Treat model output as untrusted data: validate schema and allowlist hardware commands; never execute model-generated code.
- Use visible recording indicators, explicit activation and age-appropriate controls before child-facing trials. Avoid personal data collection; review applicable school and parental consent requirements.
- Maintain test logs, tag accepted releases and record architectural decisions.
- Open questions: toy form, voice provider, battery/enclosure, offline requirements and latency targets. Resolve through prototypes rather than premature purchases.
