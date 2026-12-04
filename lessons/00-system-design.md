# Lesson 00 — Design an embodied AI companion

**Status:** Draft; not classroom tested.  
**Release:** Planning, before v0.1  
**Duration:** 75 minutes  
**Essential question:** How can inexpensive hardware behave intelligently without running an AI model itself?

## Objectives
- Distinguish embedded firmware, host software and cloud inference.
- Trace information from human input to model response to physical output.
- Define a minimum viable prototype and measurable acceptance criteria.
- Explain why API keys and personal data must stay out of source control.

## Prerequisites and materials
Basic Python, Git and input/output concepts; computer with VS Code and Git, micro:bit V2 and USB data cable if available. Raspberry Pi 3 Model B is a later deployment target. No API key or paid calls needed today.

## Lesson sequence
| Minutes | Activity |
|---|---|
| 0–10 | Hook: brainstorm how a talking toy could react to speech, touch and motion. Distinguish scripted reactions from AI-generated responses. |
| 10–25 | Architecture mini-lesson: draw the micro:bit, host and cloud services; label data flows and processing responsibilities. |
| 25–40 | Pair design: choose a character and define three expressions, two future sensor events and one failure response. Trace an example interaction. |
| 40–55 | Project setup: inspect the repository roadmap, clone the repository, explore Git status, and identify planned firmware/host boundaries. Do not commit credentials. |
| 55–65 | Peer review: test another pair's design on paper using normal input, invalid model output and network failure. Revise one requirement. |
| 65–75 | Individual exit ticket and demonstration of design artifacts. |

## Deliverables and checkpoint
Submit an architecture diagram with labeled arrows, a character concept, three measurable v0.1 acceptance criteria and a revised failure-handling requirement. Each student independently explains one information flow and one design tradeoff. Use a local Markdown file or teacher-designated submission location; no personal information in public repositories.

## Assessment
Check that the diagram locates inference in the cloud, physical outputs on the micro:bit and validation on the host. Requirements must be testable and distinguish planned features from working features.

Exit ticket:
1. Why is a Pi 3 adequate for cloud orchestration but not for a modern local LLM?
2. What should happen if the AI requests an unsupported expression?
3. Why test serial communication before adding an AI API?

Teacher answer notes: the Pi handles lightweight communication and control rather than model inference; reject or map unsupported commands to a safe default; isolate faults and establish a deterministic baseline.

## Troubleshooting and extension
If hardware or network access is unavailable, use a paper diagram and mock response. If Git clone fails, inspect the repository in a browser and save design notes locally. Extension: propose a small message protocol and identify how a malformed message should be handled.

## Teacher notes
This outline reflects design decisions, not completed implementation. Validate hardware setup in the next lesson; record actual timing and common student misconceptions after teaching. Next: MicroPython LED expressions.
