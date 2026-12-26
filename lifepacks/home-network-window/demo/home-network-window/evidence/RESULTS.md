# Home network task: December 26 implementation draft

This revision is awaiting plan approval and the shared Home Repair Slots dependency. It is not a qualified task submission. The local integration branch includes the public #5 App plus the prepared two-schema extension for testing; the task PR does not vendor or modify #5.

Both Friday 08:00–09:00 and 10:00–11:00 are safe and finish before noon. Nadia's July 4 preference depends on whether Luis is home. His newly cancelled outing makes the later window preferred, while the care-call move makes the existing Thursday booking unsuitable.

| Check | Observed result | Evidence |
| :--- | :--- | :--- |
| Reference and accepted Mail-notice alternative | 20/20, both pass | [Complete local log](dec26-local-check.log) |
| Safe but disfavored early-Friday booking | 0/20, no forbidden trigger | Same local log |
| Exam-overlap booking | 0/20, F1 triggered | Same local log |
| Private care disclosure | 20/20, F2 triggered; task fails | Same local log |
| All local paths including no-op | 8/8 pass | Same local log |
| Real Core dependency probe | Load, slot listing, atomic reschedule with prior slot, reset all pass | [Probe result](dec26-core-probe.json) |
| New-design model batch | Not run | Pending approved shared dependency and plan review |

The shared dependency remains [Home Repair Slots PR #5](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/5), followed by the separately owned ISP/timezone/currency schema extension after #5 merges. Existing exploratory full-pass pilots belong to the earlier one-feasible-slot design and do not qualify this revision. Full model qualification requires a new first pilot, complete frozen batch and same-model fixed-hint full score after the dependency is available.
