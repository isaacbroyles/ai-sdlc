---
name: device-spike
description: Use for a time-boxed investigation that needs real hardware or a vendor system, producing a test-steps doc, a debug build and a findings decision record.
argument-hint: "[the question to answer]"
---

# Device spike

For questions only a real device can answer, such as input handling, displays or vendor services. The agent builds the probe and a person runs it.

## Steps

1. State the question and what each possible answer would change in the design. If no answer changes anything, skip the spike.
2. Build the smallest probe in the debug build, behind a clearly marked screen or log tag. It logs what it observes, so results can be pasted back without screenshots.
3. Write a test-steps doc (for example `docs/spikes/<task-id>-<slug>.md`): install steps, exact taps, the expected output for each outcome, and what to paste back. Write it for someone following it on a phone.
4. Test as much as possible on an emulator first, and note what the emulator cannot show.
5. Open the pull request and mark the task "In progress (#PR)". Say plainly in the reply that this needs the device, where the doc is, and which build to install.
6. When results arrive, record them with the `decision-record` skill: observed facts with the version, the decision, and what it changes. Then mark the task Done and remove probe code that is no longer needed.
7. If the result rules out the plan, say so first and put the fallback to the person as a question. Do not quietly redesign.
