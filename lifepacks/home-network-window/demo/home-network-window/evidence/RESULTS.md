# Home network window: draft validation

The shared Home Repair Slots App is still under review in Environment PR #5. This task implementation has not been submitted for final PALE validation and has no model difficulty claim.

A local copy of #5 at `cba12d9` was extended only in `schemas/seed.schema.json` and the `home-repair-slots.list_slots` output schema. The original PALE App verifier passed. PALE Core loaded the synthetic ISP seed with a task-owned zero-asset provenance bundle, returned the expected service/timezone/currency, atomically rescheduled B1 to Friday with `prior_slot_id: S-THU-15`, and reset it to Thursday. The unextended schema rejected the same ISP seed, which is why #363 declares a shared Environment dependency.

The LifePack adapter generated three sessions with the reminder and care-call-change events. `local-run.cjs --check` passed the scripted reference, missing-household-notice, no-booking, wrong-slot, privacy-disclosure and no-op paths on the local extended App. The reference scored 20/20 and no-op 0/20. These are local integration checks, not Harbor isolation runs or qualifying model rollouts.
