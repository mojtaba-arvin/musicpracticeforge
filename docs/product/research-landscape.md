# Research and reusable references

## Research status

The research inspected multi-instrument live-practice tutors, piano practice applications, adaptive skill-feedback frameworks, and a monophonic pitch/rhythm tutor. The summary preserves observed capability, license, maturity, and limitations. It is not an architecture selection, procurement recommendation, or approval to adopt code.

Before reuse, recheck the exact repository revision, license, dependency licenses, bundled score/font/model terms, maintenance, security, and real-recording validation. Application-code licenses do not grant rights to music scores, soundfonts, recordings, or model assets.

## Open-source codebase candidates

| Project | License recorded in research | Relevant capability | Maturity and limitation |
|---|---|---|---|
| [musicTutor / instrumentTutor](https://github.com/S95F/instrumentTutor) | MIT | Real-time pitch detection/tracking, score-aligned hit/close/miss feedback, pitch cents error, timing frame error, tuner, wait mode, chord detection, Guitar Pro/MusicXML, guitar and monophonic winds | Closest multi-instrument analogue; explicitly pre-alpha, with thresholds tuned on synthesized audio and real physical-instrument recording validation still outstanding; no validated adaptive curriculum/teacher portal |
| [Pianly](https://github.com/KeerCode/Pianly) | MIT; bundled fonts/scores/models have separate terms | MusicXML/MIDI lessons, microphone/MIDI input, note-by-note guidance, wrong-note hints, chords, offline score library, practice state machine | Piano-only; custom microphone model was still described as planned; not Iranian-instrument support or long-term adaptive pedagogy |
| [SkillOS](https://github.com/DarshitaBhagat/SkillOS) | GPL-3.0 | Offline sensor-to-event-to-evaluator-to-feedback pattern, accuracy/weakest-zone/timing summaries, next-practice suggestions, guitar-coach reference | Small project; simple pitch path and no established complex-timbre/Iranian-instrument coverage; GPL-3.0 copyleft implications require review |
| [Play-by-Ear Music Instrument Tutor](https://github.com/rebeccachery/play-by-ear-music-tutor) | No root license or SPDX metadata found | Microphone/file input, pYIN monophonic pitch tracking, melody alignment, pitch/rhythm scores, rushing detection, targeted feedback | Reference only; synthesized reference tests do not establish real learner accuracy; no code reuse without an explicit license |

## Capability coverage and gaps

| Capability | Research coverage | Remaining gap |
|---|---|---|
| Microphone/live performance capture | Present in inspected practice tutors | Instrument-specific capture calibration and device quality checks |
| Pitch/note detection | Present in multiple candidates | Real target-instrument timbre, range, tuning, and noisy-room validation |
| Rhythm/tempo/timing | Score-aligned timing and drill feedback exist | Ornaments and expressive timing for target musical styles |
| Score/reference alignment | MusicXML/MIDI and score-event support exists | Iranian notation, quarter-tone systems, instrument-specific repertoire |
| Tuning/intonation | Pitch cents and tuner references exist | Calibrated tuning standards and non-12TET handling where relevant |
| Adaptive exercise selection | Tempo ramps, loops, hints, and next-practice suggestions exist | Validated long-term learner model and adaptive curriculum |
| Multi-instrument support | Guitar, piano, and monophonic wind examples | Setar, santur, tombak, tar, kamancheh, and vocal techniques |
| Teacher integration | Teacher/coach complement is described in one framework | Teacher review, assignments, and progress sharing are not established |
| Privacy/offline | Local/offline patterns exist | Learner audio consent, retention, deletion, and child safeguards |
| Pedagogical validation | Existing projects have limited or synthetic evidence | Teacher-reviewed benchmark and learner outcome study |

## Research recommendation — not an approved architecture decision

The research report recommends evaluating the MIT musicTutor audio/scoring engine as the strongest technical reference, while studying Pianly's practice interaction patterns and SkillOS's local-first adaptive-feedback pattern. It also recommends a local instrument-aware learning layer and real teacher-annotated recordings.

This is a research recommendation only. No code is selected or copied, no implementation approach is approved, and no architecture, model, audio method, device, provider, or deployment decision is made by this documentation.

## Research conclusion and limits

No inspected project establishes reliable adaptive coaching for Iranian instruments such as setar, santur, or tombak. No real-room accuracy result, teacher-validated pedagogical outcome, long-term learning gain, or production readiness is established. A pre-alpha detector or a piano/drum benchmark cannot support broad instrument coverage claims.
