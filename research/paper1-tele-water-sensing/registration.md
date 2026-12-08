# SysCon 2027: academic submission draft

Status: **draft for author review; not registered or submitted**. The PDF is an
extended abstract, not evidence that the hardware or validation has been completed.

## EDAS fields

- **Track:** Academic (Application or Research Papers)
- **Title:** Sensing in Water and Sensing with Water
- **Topic (choose one):** Systems Architecture
- **Keywords:** water-mediated sensing; systems architecture; underwater backscatter; wearable sensors; human-centered interfaces; systems verification
- **Author:** Erick Oduniyi, Intelligent Interfaces Group. Confirm the affiliation, email, authorship, and any additional contributors before registering; the current manuscript uses `erick000@media.mit.edu`.
- **Abstract:** Copy the text below. It is also used in the manuscript.

Water can serve as a setting for movement and rest, a source of physical forces, and an acoustic coupling medium for observing the body. We investigate how a person-directed sensing system can help users inspect physical conditions and decide for themselves whether to continue an activity, adjust their environment, or stop. Grounded in Tele—a live, software-defined tactile interface modeling open-water, tank, tub, suit, and dry configurations—we present a hardware-ready systems architecture for body-worn sensing and an optional water-based research chamber. The architecture decouples measurement acquisition, signal-quality assessment, person-facing presentation, and separately authorized physical actuation across explicit interface and trust boundaries. Following NASA logical decomposition and ISO/IEC/IEEE 15288 and 42010 concepts, we trace stakeholder needs to candidate requirements, generate design alternatives via a morphological matrix, and define a four-state session controller (idle, calibration, sensing, and fault). A first-order acoustic channel model separates tank clutter, tag modulation, multipath, and noise so reflected energy is not conflated with physiological state. Finally, we specify a three-stage verification plan progressing from software-in-the-loop adapter tests to benchtop tank characterization and integrated garment evaluation. The contribution is a traceable systems-engineering framework that bridges a tactile software prototype toward physical water-mediated sensing hardware while keeping software behavior, non-clinical sensing, and future actuation clearly bounded.

## Submission route and checks

The [initial author instructions](https://ieeesyscon.org/2027/authors/initial-author-instructions)
say Academic Research and Application Papers may be either a full manuscript of
up to eight pages or an extended abstract of **at least four pages**, as a PDF.
The practitioner track has different limits. EDAS says files must not have page
numbers, headers, or footers. Confirm whether references count toward the page
minimum and whether the review is anonymous with the conference if unclear.

- Paper registration **and review manuscript upload**: **December 8, 2026**. SysCon's site confirms the date; the author reports EDAS shows December 9, 04:59:59 UTC (December 8, 11:59:59 p.m. Eastern / 10:59:59 p.m. Central). The precise time is from the author's EDAS view and should be rechecked there; submit early.
- Notification: January 6, 2027. Final manuscript and author registration: February 21, 2027.
- Conference: April 12–15, 2027, Vancouver. Submission implies a commitment to register, attend, and present if accepted; authors are expected to review.
- In [EDAS](https://edas.info/N35729), register the academic paper and add the appropriate author(s); then use the Review Manuscript upload control or My Papers upload icon. Registration alone is not the PDF upload. Confirm the saved record and upload before the deadline.
- Prior to upload: author must review technical claims, references, originality/novelty, affiliation, disclosure and overlap with the poster; check the current EDAS and conference rules, the PDF, and whether the conceptual contribution is sufficiently mature. There are no experimental results in this draft; acceptance is not assured.
- Current guidance says authors of accepted academic papers submit a final version incorporating reviewer comments; it does not explicitly state a final page cap in that section. Confirm it rather than applying the practitioner's three-page limit.

## Rebuild

From this directory, run:

```sh
TEXINPUTS="./IEEE-conference-template-062824:" pdflatex -interaction=nonstopmode -halt-on-error manuscript.tex
TEXINPUTS="./IEEE-conference-template-062824:" pdflatex -interaction=nonstopmode -halt-on-error manuscript.tex
```

`manuscript.pdf` is the review draft. Check its page count and appearance after
editing. Intermediate LaTeX files may be removed; the source, abstract, and
PDF are the intended outputs.
