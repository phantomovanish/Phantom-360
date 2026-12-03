# Doctor Voice — a consent-first recorder for a doctor's visit

## What it is

A patient-held record of a medical visit: the conversation, the documentation checklist, the questions asked and answered, and a copy for both people in the room. It exists so that a visit can be reviewed, a second opinion can be informed, and a dispute can be settled by evidence instead of memory.

## The non-negotiables

1. **Both parties consent.** The patient consents, and the doctor consents on the record. In California, Penal Code 632 makes recording a confidential communication without both parties' consent a crime; a medical visit is a confidential communication. No consent, no recording.
2. **No covert recording.** The app shows a live REC indicator, the doctor can see the screen, and either party can stop the recording at any time. A hidden recorder is not a record; it is a betrayal with a battery.
3. **Local only.** The prototype stores nothing outside the browser. Nothing uploads without a second, explicit consent.
4. **The evaluation is of the record, not the person.** The checklist scores documentation — history taken, differential listed, tests explained, follow-up named, questions answered — not the doctor's worth as a human being.
5. **The doctor gets a copy.** A record that only one side can see is a weapon. A record both sides hold is evidence.

## What it does

- Records the visit with both consents, with a visible timer.
- Runs a documentation checklist against the standard of care.
- Holds notes and a transcript.
- Exports a JSON packet for a second opinion, a patient file, or a lawyer on either side.

## What it does not do

- No hidden recording, no scoring of the doctor as a person, no publication without consent, no replacement for medical advice.
- No "pin the doctor" feature. The app records a visit; it does not wage a war.

## The prototype

[`../app/doctor-voice.html`](../app/doctor-voice.html) — open it in any browser. It works offline, stores nothing, and refuses to record until both consent boxes are ticked. It is a prototype, not a deployed product: a production version needs proper consent capture, encryption, retention rules, and legal review.

## The litigation line

Mitigate now. A visit recorded with consent protects the patient and the doctor: it preserves what was said, what was ordered, and what was explained. The alternative is the number the owner quotes — a whole number, several commas, no rounding, the pi rule and a whole lot of zeroes. The record is cheaper than the litigation.
