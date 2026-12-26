# Audio analysis and learning-evidence requirements

## Purpose

This document records domain-level audio and learning-evidence semantics. It is not an audio-model design, microphone specification, device decision, API, schema, curriculum, or approved implementation contract.

## Practice-event provenance

For an authorized practice event, preserve only the fields needed for feedback:
- Pseudonymous learner/session ID and consent/guardian-consent status.
- Selected instrument, learner level/skill family, and relevant instrument/tuning configuration.
- Exercise ID/version, score or MIDI event sequence, tempo target, tuning reference, measure/beat markers, and content-rights ID.
- Recording sample rate, channel count, device/microphone class, room/noise note, and capture conditions.
- Capture time and session sequence where needed; avoid unrelated personal data.
- Raw recording reference and retention/deletion status, if raw audio is temporarily retained.
- Derived-performance feature version and confidence/uncertainty.

Avoid voiceprints, face/video, precise location, unrelated speech, contact lists, or unrelated personal details.

## Musical dimensions

Keep these dimensions separate:
- **Pitch/note:** detected pitch or note event, tuning reference, instrument range, and confidence.
- **Onset/timing:** note onset, beat position, duration, and alignment to reference.
- **Rhythm:** pattern, subdivision, meter, and deviations from the selected exercise.
- **Tempo:** target/current tempo, stability, and tempo change.
- **Tuning/intonation:** reference tuning, deviation, and uncertainty.
- **Timbre/instrument identity:** only where explicitly evaluated; isolated-note timbre is not full-performance technique.
- **Progress:** repeated attempts and teacher-reviewed improvement on the same skill/exercise.

Do not collapse pitch, timing, rhythm, and tempo into a single universal performance score. A deviation may reflect expressive timing, ornamentation, tuning, instrument configuration, microphone response, room noise, or a learner error; those causes must not be silently conflated.

## Instrument and musical-system limits

For each target instrument/style, a teacher-approved reference must define:
- Pitch range and tuning system.
- Relevant notes/tones, ornaments, rhythmic vocabulary, and expected timing flexibility.
- Reference score/MIDI/exercise representation and version.
- What constitutes an accepted performance versus an error.
- Which aspects are machine-assessable and which require teacher review.

Do not assume twelve-tone equal temperament, piano note ranges, or Western score conventions are appropriate for every Iranian instrument or style. Quarter-tone systems, ornaments, expressive timing, and instrument-specific attack/decay require explicit domain review.

## Error and confidence semantics

Distinguish:
- Audio/capture failure.
- Uncertain pitch/onset estimate.
- Instrument tuning/configuration mismatch.
- Room/microphone/background-noise artifact.
- Candidate performance deviation.
- Teacher-confirmed learner error.
- Accepted correction or practice recommendation.
- Teacher-confirmed progress/mastery outcome.

Model confidence is not learner ability, error severity, or proof of a pedagogical problem. When confidence is low or capture conditions are invalid, abstain or ask for a new recording rather than fabricate feedback.

## Teacher-reviewed labels

For teacher-reviewed feedback, preserve:
- Error category and definition.
- Severity/rubric version where used.
- Accepted correction and recommended practice focus.
- Reviewer/teacher role and pseudonymous reviewer ID.
- Adjudication status and disagreement/correction history.
- Exercise and recording versions.

Teacher labels must not be inferred from an automatic model score. A reviewer agreement/adjudication process is needed before labels are used as ground truth.

## Longitudinal learning evidence

A single recording can measure a task performance; it does not establish learning improvement. Learning evidence requires:
- Repeated attempts linked to the same learner, exercise, skill, and version.
- Recording conditions and instrument configuration.
- Teacher-reviewed performance labels or an explicitly defined assessment rubric.
- Completion and practice history where authorized.
- Teacher-confirmed mastery or follow-up outcome only where explicitly collected and consented.

Do not claim learning gain, retention, motivation improvement, or adaptive-pedagogy effectiveness from note transcription accuracy or a one-session benchmark.

## Evaluation controls

- Hold out learners, not random rows, when sessions from the same learner are repeated.
- Avoid leakage across repeated attempts, exercises, reference recordings, or near-duplicate clips.
- Evaluate by instrument, skill family, learner level, microphone/device class, room/noise, tuning, and recording condition.
- Report pitch/onset/timing errors and uncertainty separately; include false feedback and abstention rates.
- Validate on real learner recordings and teacher annotations, not only synthesized reference audio.
- Compare adaptive exercise suggestions with teacher judgment and a baseline practice path.
- Separate technical audio accuracy from pedagogical usefulness and longitudinal learning outcomes.

No instrument-specific accuracy threshold, audio model, dataset split, teacher rubric, or learning outcome has been approved.
