# #s3-validation
**Slack channel ID:** C0C04TWJ6BW
**Purpose:** S3 validation testing, including the 1000-hour endurance robot (handlebar looseness, vibration, brush wear).

**Added 2026-12-14.** New channel, not in the original seed.

## Decisions & Reasoning (Benjamin)

- **[2026-11-19] Simulated a design change on the endurance robot before committing to it.** "I've pulled out some tufts from the main brush of the 1000hr robot to simulate what it would be like if we put a groove through the whole brush to cut hair." The groove then went to the supplier (`s3-chassis-and-brush-assemblies.md`, `s3-molding.md`).
- **[2026-12-02] Run to failure, not to a fixed duration:** after a handlebar swap on the 1000hr robot, "we will be running this test for a few days and evaluating the handlebar functionality/looseness, plus any other issues that may arise from vibrations. We should run till an issue arises if any." Acceptance: "very minor only is acceptable" (12-03).
- **[2026-12-07] Loctited the left handlebar mount screws** and set a 24-hour cure: "please do not touch."
- **[2026-12-09] Read the result by eliminating the fastener:** "even previously the screws were tight still after many days of vibration testing, this means the flex now comes from the physical plastic moving, however it is very minute, compared to the large variations we are seeing last time."
- **[2026-12-14] Calibration condition for the side depth cameras.** Ryan Arya (Autonomy) found the cameras can be calibrated in the wrong position if someone presses on the handlebar; Jack Dyer proposed adding "no pressure on the handle bar" to the calibration SOP. Benjamin's addition: "and best with the handlebar down also." — [source](https://lionsbot.slack.com/archives/C0C04TWJ6BW/p1797212833941009?thread_ts=1796377075.531099&cid=C0C04TWJ6BW)
- **[2026-12-18] Main brush seal losing teeth on the 1000-hour robot: named the material as the suspect and asked for an A/B sample.** "We are using conductive additives in the rubber which seem to make tearing worse, so i'll ask the supplier of they can provide samples with and without the additives." Htet Arkar logged the wear at 328.55 cleaning hours. Jack Dyer questioned whether DV seals had the additive at all; no reply captured. — [source](https://lionsbot.slack.com/archives/C0C04TWJ6BW/p1797567125922229?thread_ts=1797559417.955259&cid=C0C04TWJ6BW)
- **[2026-12-22] More teeth torn at 391.63 hours;** asked whether he had a seal to check at the supplier: "Not yet, they should be ready today." — [source](https://lionsbot.slack.com/archives/C0C04TWJ6BW/p1797919008646889?thread_ts=1797904475.425129&cid=C0C04TWJ6BW)

## Notable Exchanges
- "sounds like a win to me so far" (12-03) on the swapped handlebar.

## Recurring Themes / Principles Observed
- Holds cure-time discipline (24 h Loctite rest), as in `temp-traction-motor.md`.
- Isolates the variable: tight screws rule out the joint, so the remaining flex is the part.
- *(2026-12-28)* Tests a material hypothesis by changing one ingredient (with and without additive), the same one-variable habit as his sonar and traction-motor work.

## Referenced Files (not content-readable)
- None captured.

## Coverage note
**Thin.** Built 2026-12-14 from his 6 messages (2026-11-19 → 12-09).

**[2026-12-28 refresh]** Added his 3 messages 2026-12-14 → 12-22, threads read in full.
