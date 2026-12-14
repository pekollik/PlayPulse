# MAO-HIP — Prototype 0.1

**Mobile Arcade Orchestra – Handheld Instrument Prototype**

**Date:** 14 December 2026  
**Status:** Experimental prototype (architecture not yet tested)  
**Platform:** Lenovo Legion Go / Strudel  
**Parent:** [PlayPulse](../../README.md)

## 1. Objective

Transform a handheld gaming computer into a programmable electronic musical instrument by combining game controller interaction, algorithmic composition and live coding.

MAO-HIP is intended to serve as the principal conducting instrument of the Mobile Arcade Orchestra, controlling its core musical loops, rhythmic patterns and transitions during proposed ABOAGORA performances and demonstrations. It explores how gaming gestures and interaction conventions can be repurposed for real-time musical performance.

## 2. System architecture

- Hardware: Lenovo Legion Go with integrated game controllers and touchscreen.
- Musical engine: Strudel live-coding environment.
- Interaction layer: JavaScript Gamepad API.
- Audio output: Integrated speakers, headphones or external sound system.
- Operating principle: Standalone, browser-based performance without a conventional DAW.

## 3. Interaction design

- Left controller: Percussion, rhythmic density and pattern selection.
- Touchscreen: Algorithmic composition and code editing.
- Right controller: Melody, synthesis and sound manipulation.

Physical controller gestures modify predefined musical parameters while algorithmic patterns provide continuous musical structures.

## 4. Musical aesthetics

The initial sound palette draws on Kraftwerk, Tangerine Dream, musical minimalism and early electronic video game music. The emphasis is on repetition, gradual transformation, rhythmic variation and the interplay between automated musical processes and human intervention.

## 5. Minimum viable prototype

- [ ] Continuous playback of a Strudel composition.
- [ ] Recognition of physical game controller inputs.
- [ ] Real-time modification of at least one musical parameter through a controller.
- [ ] Simultaneous algorithmic playback and physical interaction.

## 6. Research questions

- How can gaming gestures become musical gestures?
- How does physical interaction complement textual live coding?
- Can a handheld gaming device function as an expressive algorithmic musical instrument?

## 7. Deliverables

- Working experimental prototype.
- Commented JavaScript and Strudel source code.
- Controller mapping documentation.
- Short audiovisual demonstration.
- GitHub project documentation and README.

## 8. Future development

Subsequent prototypes may incorporate external instruments, multiplayer interaction and distributed musical participation through smartphones.

MAO-HIP serves as an experimental instrument within the wider Mobile Arcade Orchestra and PlayPulse research framework, supporting future participatory performances and artistic research demonstrations. The conductor maintains the core rhythmic structure while participants explore their own musical patterns. Distributed synchronization is a future development goal, not an implemented feature.

## Proposed signal flow

Physical controllers → JavaScript Gamepad API → Strudel → Audio output.  
Touchscreen → Strudel code editing.

## First engineering priority

Establish a working connection between one physical controller input and one Strudel musical parameter. The Gamepad API integration is the principal technical uncertainty; the proposed architecture has not yet been tested.

**Suggested standalone repository name (if later needed):** mao-hip

**Design principle:** Play the code. Code the play.

## Related research

- [Pinball Wizardry](https://github.com/pekollik/pinball_wizardry)
- [Kraftwerk Instrumentation](https://github.com/pekollik/Kraftwerk)

## Resources

- https://strudel.cc/
- https://hardwaretester.com/gamepad
