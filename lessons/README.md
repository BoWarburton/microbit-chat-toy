# Microbit Chat Toy — Curriculum

Audience: advanced high-school computer science students with introductory Python experience. Suggested lesson length: 75 minutes, adjustable. Teacher exemplar first; all outlines remain drafts until tested.

## Planned sequence

| Lesson | Release | Topic | Evidence |
|---|---|---|---|
| [00](00-system-design.md) | Planning | System design and project setup | Architecture diagram and requirements |
| 01 | v0.1 | MicroPython expressions | Working LED faces |
| 02 | v0.1 | USB serial protocol | Host sends valid and invalid commands |
| 03 | v0.1 | LLM API and structured outputs | Validated text and emotion |
| 04 | v0.1 | Integration and failure testing | Demonstration and test log |
| 05 | v0.2 | Linux and headless deployment | Pi runs prototype |
| 06 | v0.3 | Voice pipeline | Push-to-talk demonstration |
| 07 | v0.4 | Event-driven sensors | Safe physical reactions |
| 08 | v0.5 | Personality, memory and privacy | Configurable character and reset test |
| 09 | v0.6 | Streaming and concurrency | Interruption and latency measurements |
| 10 | v1.0 | Physical product integration | Enclosure, power and usability tests |
| 11 | v2.0 | Optional offline AI | Benchmark comparison |

Lesson numbering and pacing are provisional. Split or combine lessons based on real development and classroom observations.

## Authoring convention

Create one Markdown outline per lesson as development progresses. Include status, version, duration, objectives, prerequisites, materials, timed sequence, student task, checkpoint, assessment evidence, individual understanding questions, troubleshooting, extensions, and teacher notes. Link to tested code and record the commit or release used. Distinguish expected behavior from observed results; revise after hardware and classroom trials.

Students should predict, implement, test, explain and modify code, not simply reproduce AI-generated solutions. In pairs, rotate driver/navigator roles and require individual explanations. Use teacher-approved API access with spending limits; never publish credentials, private audio or student information. Offer a mocked AI path when API access is unavailable.
