# Data readiness, rights, and learner privacy

## Current readiness

**Data readiness: CONDITIONAL GO for a narrow, teacher-reviewed practice coach. Product status: DEFER.**

A conditional evaluation may use learner-authorized recordings and commissioned/licensed exercises. There is no public dataset that validates adaptive pedagogy or learning improvement for Iranian instruments.

The critical missing data are teacher-verified error annotations and progress outcomes for real learners playing the selected instrument in ordinary rooms, across instruments, tunings, microphones, skill levels, and teaching methods.

## Primary acquisition route

The research recommends:
- Select one instrument, learner level, and skill family with a teacher partner.
- Commission or license reference exercises and teacher performances.
- Record score/MIDI events, tempo, tuning, technique boundaries, and permitted uses.
- Collect learner practice clips under clear purpose-specific consent, with guardian consent where required.
- Derive note/onset/tempo features and obtain teacher-reviewed labels.
- Collect repeated practice attempts against the same exercise to measure progress, not only one-session transcription accuracy.
- Keep raw audio only as long as needed; no model-training use by default.

No teacher partner, school, learner cohort, first instrument, curriculum, data agreement, or sample has been obtained.

## Commercial-compatible component benchmarks

These assets can test narrow technical tasks. They are not student-learning datasets or proof of adaptive pedagogy.

| Dataset | Published scope | Rights/access recorded | Appropriate use and limitations |
|---|---|---|---|
| [Groove MIDI Dataset](https://magenta.tensorflow.org/datasets/groove) | 13.6 hours, 1,150 MIDI performances, over 22,000 measures, ten drummers, tempo/style metadata, audio aligned to MIDI within about 2 ms | CC BY 4.0; attribution required | Rhythm, onset, tempo, and timing fixtures for drums. Drum mapping is Roland TD-11-specific and differs from General MIDI for some pitches; not a benchmark for Iranian string instruments or singing |
| Expanded Groove MIDI | Expanded drum-transcription variant; publisher offers MIDI-only data of about 103 MB | CC BY 4.0; pin exact version and cite source paper | Larger drum-focused evaluation option only if the first instrument is percussion |
| [NSynth](https://magenta.tensorflow.org/datasets/nsynth) | 305,979 four-second monophonic notes from 1,006 instruments, with pitch, velocity, instrument-family/source, and timbral-quality metadata | CC BY 4.0; attribution required | Isolated-note pitch/timbre tests. Not full performances, rhythm, technique, score-following, or learner outcomes |
| [MusicNet](https://zenodo.org/records/5120004) | 330 classical recordings and over one million note-level labels for timing, instrument, and metrical position; trained musicians verified labels, with an estimated 4% labeling error | CC BY 4.0 on the Zenodo record; inspect per-recording audio/MIDI provenance before commercial reuse | Polyphonic note/instrument alignment reference. Classical repertoire and recording conditions do not represent the Iranian-instrument target |
| [OpenScore Lieder](https://github.com/OpenScore/Lieder) | More than 1,200 nineteenth-century songs with score, lyrics, and structured metadata; MuseScore files can be converted to MusicXML/PDF/MIDI | Repository LICENSE is CC0 1.0; the license disclaims responsibility for clearing third-party rights; inspect each score/lyric provenance | Score parsing, notation-to-event fixtures, and exercise-format tests; not an audio/performance benchmark or Iranian repertoire |
| [Open Music Theory](https://viva.pressbooks.pub/openmusictheory/) | Interactive music-theory textbook | CC BY-SA 4.0; attribution and ShareAlike obligations apply to adapted material | Theory-content reference, not learner-performance data |
| [Mutopia Project](https://www.mutopiaproject.org/) | Public-domain-focused score repository with contributor-selected licenses | No single blanket license; inspect the license and provenance of each item | Supplementary notation/exercise source only after item-level rights checks |

## Non-commercial and research-only assets

| Dataset/source | Published scope | Rights/access recorded | Limitations |
|---|---|---|---|
| [MAESTRO v3.0.0](https://magenta.tensorflow.org/datasets/maestro) | 1,276 piano performances, about 198.7 hours, approximately 3 ms audio/MIDI alignment | CC BY-NC-SA 4.0; non-commercial/share-alike; commercial use or training requires separate permission | Piano-only; not an Iranian-instrument benchmark; MIDI-only copy remains under the same license |
| [HamNava](https://navaalab.github.io/resources/dataset/hamnava.html) | 6,000 five-second Iranian classical excerpts, eight instruments plus vocals, multi-label annotations | Publisher restricts use to non-commercial academic/research purposes | Instrument-presence/timbre reference, not learner performances, note-level timing, technique assessment, or pedagogical feedback |
| [Nava](https://navaalab.github.io/resources/dataset/nava.html) | Publisher page reports about 40 hours, seven dastgahs, and five Persian instruments; a 2026 paper reports 1,786 solo pieces by 40 artists and about 55 hours | Publisher restricts use to academic/research purposes | Reconcile the 40h/55h discrepancy; no student skill labels or longitudinal learning outcomes |
| MAJEPPA | 4,672 symbolic MIDI performances (~5.5 million notes) derived from 3,979 public videos; expertise/context metadata and score alignments | Mixed licensing; source-video and derivative MIDI rights are not a blanket permissive grant; research/rights review required | Piano expertise/context and score alignment, not raw audio or teacher-verified learner progress; group by recording and score to avoid leakage |
| TELMI Open Database | Teacher/master-practitioner performance examples and pedagogical technique data, including violin bowing, vibrato, intonation, articulation, and shifting | Consortium-owned; science/research use only; no commercial use or redistribution without explicit owner consent | Technique/pedagogy reference, not a commercial corpus or proof of broad student longitudinal data |
| Persian MusicGen (PMG) | 170,011 Persian music clips, supervised/unsupervised audio, metadata, tempo/tags, and stems | CC BY-NC 4.0; non-commercial only; underlying track/song/artist rights need review | Persian music representation/tagging, not learner performance or error labels |
| Piano Syllabus Dataset | 7,901 solo piano recordings, 11 syllabus levels, linked audio/MIDI and difficulty metadata | Zenodo labels it Research use only; linked audio availability is not permission to download/redistribute | Piece difficulty is not a measurement of a specific learner's ability or progress |
| Music Learner Performance Dataset (Kaggle) | A 2026 paper reports 8,867 learner-session rows from 1,245 learners, with skill labels and practice/performance metrics | License, provenance, collection protocol, consent, label adjudication, and underlying audio availability were not independently verified | UNVERIFIED research lead only. Do not treat as ground truth or commercial training data until source files and rights are audited; split by learner, not random row |

## Evidence and data gaps

- Public benchmarks support component tasks such as rhythm, pitch/timbre, transcription, score parsing, or piece-difficulty estimation.
- They do not establish adaptive pedagogy, learner improvement, motivation, retention, or teacher acceptance for Iranian instruments.
- HamNava and Nava are culturally relevant but research-only and recognition-oriented.
- MAESTRO, PSyllabus, TELMI, MAJEPPA, and PMG have non-commercial/research or mixed-rights limits.
- A public dataset host or open-access paper does not automatically grant rights to the underlying recording, performance, composition, arrangement, score edition, lyrics, or model training.
- No raw learner audio, teacher annotations, or longitudinal progress corpus is available in this repository.

## Minimum learner-practice data contract

For each authorized practice event, collect only what is needed:
- Pseudonymous learner/session ID; age band only if necessary; selected instrument, level, and consent/guardian-consent status.
- Exercise ID/version, score/MIDI event sequence, tempo target, tuning reference, measure/beat markers, and content-rights ID.
- Recording sample rate, channel count, device/microphone class, room/noise note, and instrument/tuning configuration.
- Derived performance events: detected pitch/note, onset, duration, tempo, confidence, and alignment to reference.
- Teacher labels: error category, severity, accepted correction, rubric version, reviewer role, and adjudication status.
- Repeated-attempt sequence, completion, teacher-confirmed mastery, and follow-up retention only where authorized.
- Retention deadline, raw-audio deletion state, derived-feature retention basis, correction/withdrawal, and access audit.

Avoid voiceprints, face/video, precise location, unrelated speech, contact lists, and unrelated personal details. If singing is in scope, treat voice recordings as especially sensitive, particularly for children. Keep learner identity separate from audio and assessment records.

## Child, privacy, and copyright safeguards

- **COPPA (US, if applicable):** FTC guidance treats audio recordings containing a child's voice as personal information. A narrow voice-file exception is not a safe assumption for a coach that retains session history, analyzes progress, or trains models. Assess verifiable parental consent and notice.
- **GDPR (EU, if applicable):** for services offered directly to children where consent is the legal basis, Article 8 sets the default age at 16, with Member States able to lower it to no less than 13; reasonable efforts to verify parental authorization are required below the applicable age.
- **Iran:** no Iran-specific child-audio, educational-data, or music-copyright opinion was established in research. Obtain local counsel review before collecting minors' audio or distributing licensed music content.
- **Copyright:** composition, arrangement/edition/notation, performance, and sound recording are separate rights. A public-domain composition does not make a modern performance, arrangement, recording, lyrics edition, or score engraving public domain.
- **Model training:** display/playback or research permission does not automatically authorize training. Record an explicit training-permission flag and exclude unknown, non-commercial, and research-only assets from commercial training.
- **Learner ownership:** terms should grant only the narrow permission required to process a submitted performance for feedback. Do not use learner audio for model training, public demos, or cross-tenant improvement by default.

## Conditional acceptance path

A bounded evaluation may be considered only after one instrument, one learner level, and one skill family are selected with a teacher partner; the reference exercises and teacher performances are commissioned/licensed; learner/guardian consent and privacy controls are approved; and a representative recording set with teacher-adjudicated labels is available.

The evaluation must cover real rooms, microphones, instrument models, tunings, skill levels, noisy conditions, and repeated attempts. Measure technical audio accuracy separately from teacher-rated feedback usefulness and longitudinal learning outcomes. Synthetic MIDI/event fixtures can test deterministic alignment and progression logic; they cannot establish real-instrument accuracy or learning improvement.
