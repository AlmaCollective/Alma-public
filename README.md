# ALMA

**Human-led physiological research for technology that could support attention without taking over meaning.**

ALMA investigates whether technology can help a person attend to their own body while keeping the person — not the algorithm — as the authority over what their experience means.

ALMA is at an early stage and has no empirical results to report yet. This page describes the current question, the current study design, and a longer-term hypothesis, and keeps them explicitly separate.

## The question

A body-sensing system can move in a single step from a change in a signal, to an inferred state, to an output: an alert, a label, a recommendation. ALMA starts from the position that these are different steps — measuring a signal, making a physiological inference, and deciding what an experience means — and that the last one belongs to the person living it.

That position leads to a long-range question: could technology support someone's attention to their own body without telling them what they feel? ALMA does not begin there. It begins with a narrower question that has to be answered first:

> When a person marks a moment in their own experience, is there reproducible structure in their measurable physiology around that moment, beyond what appears around appropriate reference and control moments?

## What ALMA is investigating now

The first study, Study 0, treats this as an existence question, not a classification problem. It does not try to recognise states or predict marks. It asks whether a family of physiological witnesses, specified before analysis, shows reproducible structure around self-marked moments beyond what reference and control windows show.

The design includes:

- **Voluntary marks** placed by the participant.
- **Matched reference windows** from the same recording, and **random or prompted control marks** where appropriate.
- **A pre-specified witness family** — measures and windows are fixed before the data are examined.
- **A model of marking history** — marks may have their own timing regularities, so a null model of when marks occur is needed to avoid mistaking the rhythm of pressing for physiological structure.
- **Physiological timing constraints** — analysis windows respect modality-specific physiological latencies and the timescales on which different signals can plausibly vary.
- **Modality-specific eligibility** — a channel contributes only where its signal quality and timing support the comparison.
- **Autocorrelation and effective sample size** — physiological time series are not independent samples, and the statistics account for that.
- **Raw-versus-derived provenance** — every analysed quantity is traceable to its source stream, with raw, device-processed, filtered, resampled and derived representations distinguished explicitly.

A null result is a legitimate outcome. The design is meant to be able to conclude "no evidence of structure" and have that conclusion mean something.

## HERE / t0

The central object is a mark: the participant presses HERE at a moment of their own choosing, creating a time point, t0, within continuous lived and physiological time.

t0 is an observational anchor. ALMA does not assume that it:

- coincides with a physiological boundary, onset or "transition";
- precedes, follows or coincides with any particular physiological change;
- carries emotional, diagnostic or semantic content.

The mark records only that *the person chose this moment*. Whether anything measurable is organised around it — and if so, where in time relative to it — is the question, not the premise.

## Why measurement provenance matters

If the question concerns the seconds around a mark, the mark's timestamp is itself a measurement with error. A press passes through mechanical, electrical, software and storage stages before it becomes a stored time; each stage can add delay and jitter. Physiological channels carry their own sampling, filter delays and, often, resampling. If none of this is measured, apparent structure around t0 can be an artefact, and real structure can be blurred away.

ALMA therefore treats the timing chain as part of the evidence. It aims to measure marker latency rather than assume it, to record marks and physiology on a shared clock where the hardware allows, to keep native timestamps and treat resampled or processed signals as derived, and to state explicitly what is not synchronised.

## Relation to existing work

Voluntary marking is not new. Research on voluntary action and interoception has compared self-initiated and externally triggered actions alongside cardiac and respiratory recordings (e.g. Park et al., *Nature Communications*, 2020), and open datasets include spontaneous versus prompted self-reports with multimodal physiology (e.g. OpenNeuro ds008836). These studies form relevant prior art for ALMA, which does not claim novelty for marking itself.

Where ALMA's design may differ is narrower, and is under investigation rather than established: a participant-selected t0 carrying no assigned content; measured latency and timing provenance for that anchor; per-modality eligibility; explicit modelling of mark timing; and a conservative, pre-specified decision rule. ALMA's own dataset review, which was not exhaustive, did not find a physiological dataset reporting a measured press-to-timestamp latency. That describes what was found, not what exists.

## The longer hypothesis

Everything in this section is conditional and untested.

If reproducible, individual physiological structure around self-marked moments were demonstrated across sessions and over time, ALMA might then study whether such structure could support a subtle human-facing cue. That cue would mean only: *come back to your body and notice.* It would not mean "you are stressed", "you are anxious", "this signal means X" or "you should do Y".

A further hypothesis is capability transfer: that repeated interaction of this kind might strengthen a person's independent awareness of their own body, so that technological support could recede rather than create reliance.

Neither step follows from Study 0. A positive Study 0 result would indicate structure around marks under the tested conditions. It would not show that this structure precedes awareness, that it can be tracked in daily life, or that any cue would help.

## Principles

- **Human authority over meaning.** Technology may measure and model; the person remains the authority over what their experience means.
- **Evidence before interpretation.** Signal detection, physiological inference and human meaning are kept as separate steps.
- **Preserve before compressing.** Multimodal physiological structure is not reduced early to a single score or label.
- **Better silence than a wrong intervention. Uncertainty must be allowed to produce no positive claim in analysis now, and no intervention in any future system.
- **Contact, not control.** Technology should support a person's relationship with their own body, not replace it.
- **Capability rather than dependence.** If support is ever offered, its aim is to increase independent human capability.

## Current work

- Formalising and implementing the Study 0 protocol, including its pre-specified witness family, controls and decision rule.
- Preparing to characterise the acquisition timing chain — marker latency, cross-channel synchronisation and provenance — on research-grade multichannel hardware.
- Reviewing prior work and open datasets, including analogues against which the Study 0 design can be checked.

## What ALMA does not currently claim

ALMA does not claim to:

- detect hidden states, transitions, emotions, stress or symptoms;
- know what any physiological pattern means for a person;
- show that physiological change precedes conscious awareness;
- diagnose, monitor or treat any condition — ALMA is not currently a medical device or clinical tool;
- have tested any feedback, cue or intervention;
- be the first to study voluntary marks alongside physiology.

---

*Raluca-Adelina Luca · independent researcher*
