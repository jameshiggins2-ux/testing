# Falls from height: Key Word Entry Tool (KWET)
## Draft question set for review
**Version:** Draft 1, 5 August 2026
**Author:** James Higgins, Design Lead, Intervention Design and Planning
**Input from:** Simon Bidwell (structure and question framing)
**Status:** For comment before build
---
## 1. Purpose
The KWET is an inspector observation tool. Inspectors complete it after a focused assessment on a residential construction site in the Q2 campaign (October to December 2026).
It exists because we can see from the harm data that there is a problem, but we cannot see the why. The tool gives us eyes on the ground and captures what is actually happening on site at the time of an assessment.
What it is:
- A structured record of what the inspector saw and was told
- A way of turning the assessment into data rather than a free text box in ATLAS
- A test of what we can and cannot see through the assessment channel
What it is not:
- A research instrument
- A way of measuring motivations, beliefs or behaviour change
- A compliance checklist
An honest position we should hold: some things will come back mostly as "unable to determine". That is a finding, not a failure. It tells us the assessment channel is not reaching that part of the problem, and points us at levers outside WorkSafe.
---
## 2. Design constraints
- Completion budget of roughly five minutes, on a phone, on site or in the vehicle straight after
- Tap-through where possible, minimal free text
- One question on screen at a time
- Skip logic so inspectors only see what applies
- The output summary should be useful to the inspector for their own write up, not just useful to us
The five minute budget is the make or break constraint. If it takes longer, completion rates drop and the dataset is not worth having.
---
## 3. Structure
Simon's order, which we are keeping:
1. Context: what site, what building, who is here
2. What fall risks are present
3. How the PCBU identified them
4. What is actually in use (work as done)
5. Triggered detail: transitions, fragile surfaces, scaffolding
6. How well controlled
7. Overlapping duties and supervision
8. Worker understanding, as validation
9. What the inspector did
Questions marked **[Core]** are asked on every assessment. Questions marked **[Triggered]** only appear if an earlier answer opens them.
---
## 4. Draft questions
### Section 1: Site context
**Q1. What kind of construction activity is being undertaken at the site? [Core]**
Single select
- New build, including site preparation
- Maintenance or renovation
- Demolition
- Other
**Q2. What kind of building or structure? [Core]**
Single select
- Residential, up to and including 2 full storeys
- Residential, 3 storeys
- Residential, more than 3 storeys
- Non residential
- Other
*Note: the 2 storey split matters because scaffold work is not notifiable in residential up to and including 2 full storeys. Keeping three residential options gives us both the scope line (3 storeys and under) and the notification line.*
**Q3. Main activity of the PCBU being assessed [Core]**
Single select
- Building construction
- Roofing
- Painting and decorating
- Electrical services
- Plumbing
- HVAC
- Scaffolding erection and dismantling
- Another construction service
- Another sector
**Q4. Involvement of other PCBUs [Core]**
Single select
- The PCBU assessed is the only one on site for the whole project
- The PCBU assessed is the only one on site now, but others will work here during the project
- Multiple PCBUs are on site now
- Unable to determine
**Q5. Site location [Core]**
- *Decision needed. Can this pull through automatically from ATLAS, or does the inspector enter it? We need it to break out Auckland. See section 6.*
---
### Section 2: Fall from height risks present
**Q6. What fall from height risks are present on this site? [Core]**
Tick all that apply
- Work accessing the exterior of a building or structure, including roof
- Work on the inside of a building with exposure to internal voids or openings
- Work on or around potentially fragile surfaces, for example skylights, brittle roofing, translucent panels, asbestos cement sheet
- Excavations, trenches or holes
- Work from a ladder or step ladder
- Another fall from height risk (free text)
- No fall from height risk present at the time of assessment
*Inspector prompt on screen: "Think about the whole site and the whole job, not just what is happening in front of you right now."*
---
### Section 3: Risk identification and planning
**Q7. Which best describes the PCBU's identification of fall from height risks, based on the information available through the assessment? [Core]**
Single select
- Adequate identification of foreseeable risks
- Partly identified, gaps present
- Inadequate identification
- Not enough information to judge
**Q8. What form does the fall risk planning take? [Core]**
Single select
- Written plan, specific to this site and this work
- Written plan, but generic or not matched to this site
- Verbal direction only
- Nothing in place
- Unable to determine
*Inspector prompt on screen: "If they say they have a plan, ask to see it, and ask whether it covers the task happening today."*
---
### Section 4: Work as done, access and controls
**Q9. What equipment is in use for access and fall control at the time of the assessment? [Core]**
Tick all that apply
- Ladder or step ladder
- Fixed scaffolding
- Mobile scaffolding
- EWP
- Edge protection
- Covers, barriers or physical protection over voids or fragile surfaces
- Safety nets
- Harness and fall arrest
- Another type of equipment (free text)
- None in use
**Q10. Was other access equipment available on site but not used for this task? [Core]**
Tick all that apply
- Ladder or step ladder
- Fixed scaffolding
- Mobile scaffolding
- EWP
- Other (free text)
- Nothing else available on site
- Unable to determine
**Q11. Does the access equipment in use suit the task? [Core]**
Single select
- Suits the task
- A ladder is being used where a platform or scaffold would suit the task
- Another mismatch between access and task (free text)
- Unable to determine
**Q12. Was the access choice planned before work started, or decided on the day? [Core]**
Single select
- Planned in advance
- Decided on the day
- Unable to determine
**Q13. What reason was given for the access choice? [Triggered by Q11: mismatch, or Q12: decided on the day]**
Tick all that apply
- Time pressure, or the task seemed quick
- Equipment not available
- Cost
- Habit or usual practice
- No reason given
- Other (free text)
*This is the single most valuable question for the ladder thread. It is the closest we get to the why through this channel.*
---
### Section 5: Transitional and short duration tasks
**Q14. What stage of work was being done at the time of the assessment? [Core]**
Single select
- Main build work
- Setting up or installing access
- Dismantling or removing access
- Finishing or clean up
- A short, unplanned or one off task
- Unable to determine
**Q15. Were fall controls in place for the task happening at the time, including short jobs? [Core]**
Single select
- Controls in place and matched to the task
- Controls present but weakened, removed or incomplete
- No controls in place
- Not applicable, no exposure at the time
- Unable to determine
*Inspector prompt on screen: "Does the risk assessment cover these moments, or only the main build?"*
---
### Section 6: Fragile surfaces and voids
**Q16. How are fragile surfaces, roofs or voids being managed? [Triggered by Q6: fragile surfaces or internal voids]**
Single select
- Physically covered, secured or barriered
- Marked or signposted only
- Verbal warning only
- Nothing in place
- Unable to determine
*We expect a high rate of "unable to determine" and a low number of triggers here. That result is itself the evidence for reaching this thread through routes other than WorkSafe assessments.*
---
### Section 7: Scaffolding
**Q17. Is the scaffold over 5 metres? [Triggered by Q9: fixed scaffolding]**
Single select
- Yes
- No
- Unable to determine
**Q18. Is the scaffold inspection record current? [Triggered by Q9: fixed scaffolding]**
Single select
- Yes, current
- Out of date
- No record available
- Unable to determine
**Q19. Has the subcontractor using the scaffold done their own check before use? [Triggered by Q9: fixed scaffolding, and Q4: multiple PCBUs]**
Single select
- Yes, and can describe or show it
- No, relying on the Certificate of Competence or the head contractor
- Unable to determine
*This tests the assumption that subbies see a CoC and consider it fine to use without doing their own checks. Worth confirming the wording with Steve and with SARNZ.*
*Gap: is there anything else on scaffolding worth asking here? Simon left this open. Note the scope exclusion: design, erection, alteration or dismantling of scaffolding requiring a CoC holder is out of scope for the intervention, but observations are still useful intelligence.*
---
### Section 8: Control of risk
**Q20. Which best describes the PCBU's control of fall from height risks, based on the information available through the assessment? [Core]**
Single select
- Adequate control of foreseeable risks
- Partly controlled, gaps present
- Inadequate control
- Not enough information to judge
---
### Section 9: Overlapping duties and supervision
**Q21. Is it clear who is responsible for managing fall risk on site today? [Triggered by Q4: multiple PCBUs, or others coming]**
Single select
- Yes, a named person, and workers spoken to know who it is
- Yes, a named person, but workers spoken to did not know who it is
- No one clearly responsible
- Unable to determine
**Q22. Is anyone checking what other trades or subcontractors are doing at height? [Triggered by Q4: multiple PCBUs]**
Single select
- Yes, checks are happening and can be described or evidenced
- Arrangements described, but no evidence checks actually happen
- No monitoring happening
- Unable to determine
*Inspector prompt on screen: "A toolbox talk or a group chat describes an arrangement. Ask what happened the last time something was wrong."*
**Q23. Was site management or supervision present at the time of the assessment? [Core]**
Single select
- Yes
- No
- Unable to determine
---
### Section 10: Worker understanding
Simon's point: it does not matter much what the business says it has in place. The test is whether the people doing the work understand the risk and the controls. This is the validation layer.
**Q24. Based on talking to workers, how well do they understand the fall risks and controls for their work? [Core]**
Single select
- Good understanding of the risks and the controls
- Some understanding, gaps present
- Little or no understanding
- No workers available to speak to
**Q25. Do workers from other businesses on site understand the fall risks and controls? [Triggered by Q4: multiple PCBUs]**
Single select
- Good understanding of the risks and the controls
- Some understanding, gaps present
- Little or no understanding
- No workers from other businesses available to speak to
---
### Section 11: What the inspector did
**Q26. What action was taken? [Core]**
Tick all that apply
- No action needed
- Verbal direction
- Guidance shared
- Letter
- Improvement notice
- Prohibition notice
- Referral or escalation (LBP complaint, Site Safe, other)
**Q27. What guidance was provided? [Triggered by Q26: guidance shared]**
- *Decision needed. A dropdown of 20 guidance documents will not work on a phone. Suggest a short list of the five most used for falls from height, plus "other".*
**Q28. Anything else significant on site that these questions did not cover? [Core]**
Free text, one box, short
*Keep this to one free text box for the whole tool. Safety netting is the clearest example of a control failure the four threads do not cover.*
---
## 5. How this covers the strategic objective
The strategic objective: PCBUs undertaking residential construction in Auckland can show that they are identifying, controlling and monitoring falls from height risks before work starts and as work changes.
| In practice, PCBU management and supervisors are... | Covered by |
|---|---|
| 1. Assessing risk before work starts | Q7, Q8, Q12 |
| 2. Choosing appropriate controls | Q11, Q20 |
| 3. Using access equipment that matches the task, meets standards, and is regularly inspected | Q9, Q10, Q11, Q17, Q18 |
| 4. Checking fall controls for short duration and transitional tasks | Q14, Q15 |
| 5. Identifying and controlling brittle surfaces, roofs and concealed voids | Q6, Q16 |
| 6. Monitoring subcontractors where duties overlap | Q21, Q22, Q19 |
| 7. Co-ordinating and communicating on safety between all parties, including workers | Q23, Q24, Q25 |
| 8. Taking action when controls are missing, weak or not used | **Weakly covered. See below.** |
**Objective 8 is the honest gap.** Whether a PCBU acts when a control is missing or has been bypassed is something you measure over time, not something you can see in a single visit. Q22 gets closest by asking what happened the last time something was wrong, but it is a proxy.
Options:
- Accept the gap, note it, and pick it up in the qualitative strand
- Add a question asking whether the inspector saw evidence of a previous issue being fixed, accepting a high "unable to determine" rate
Recommend the first. The second inflates the tool for a low quality answer.
---
## 6. Decisions needed before build
1. **Question count against the five minute budget.** As drafted there are 28 questions, 18 of them core. Most are single tap. Estimated completion is four to six minutes for a straightforward site. This needs testing with inspectors before we commit. If it needs cutting, the first candidates are Q10, Q25 and Q23.
2. **Location capture.** Does address or region pull through from ATLAS automatically, or does the inspector enter it? We need this to break Auckland out from the national dataset. This is the one field the whole regional analysis depends on.
3. **Linking to enforcement records.** If an improvement notice is issued, can the KWET record link to the notice in ATLAS, so we can see what the notice was for and what followed? Currently unclear how the data connects up.
4. **Association membership.** Do we capture whether the PCBU belongs to SARNZ, Certified Builders, Roofing NZ or similar? Useful for sector engagement targeting and for feeding back to industry. But it is another question, and reliability is uncertain. Simon's version dropped it. Decision required.
5. **Vulnerable workers.** This was in the earlier KWET measures list (young workers, labour hire, language support) but is not in either draft. It connects to Q24. Decision required on whether it comes in or stays out. Note that scope was deliberately narrowed away from vulnerable workers during the strategic objective workshop.
6. **Guidance list length.** Five options plus "other", or the full list?
7. **Free text.** One box only, or free text options inside individual questions? Simon's view is that open boxes are where completion drops off. Recommend one box only.
8. **"Unable to determine" as a standard option.** Recommend it appears on every judgement question. It is a real answer and we want to count it.
---
## 7. Still to do
- Test the wording with inspectors before build. Simon's point: bring Krista, Leal and Byron into the design conversation now rather than handing over a finished thing.
- Confirm the scaffolding questions with Steve and consider SARNZ input.
- Check against the existing Regulatory Assurance Focus Tool for falls from height and the Construction Assessment Focus Tool, to avoid duplicating what inspectors already work through.
- Agree with Leal and Byron what the analysis looks like at the end of December, and what post campaign inspector workshops would cover, including what inspectors could not capture.
- Build estimate from Krista is roughly two weeks worst case.
- Plan a refinement point after the first few assessments.
---
## 8. Output summary for ATLAS
The tool produces a plain text block the inspector copies into ATLAS. Following the Agriculture pattern, but structured so it reads as a record rather than a list of codes.
Draft format:
```
FFH Q2 2026 | Residential Construction | [Region]
CONTEXT
Activity: New build
Building: Residential, up to 2 storeys
PCBU main activity: Roofing
Other PCBUs on site: Multiple PCBUs on site now
RISKS PRESENT
Exterior and roof access; potentially fragile surfaces; ladder work
IDENTIFICATION AND PLANNING
Risk identification: Partly identified, gaps present
Planning: Verbal direction only
WORK AS DONE
In use: Ladder; edge protection
Available but not used: Mobile scaffolding
Access suits task: Ladder used where a platform would suit
Access choice: Decided on the day
Reason given: Task seemed quick
TRANSITIONS
Stage of work: Finishing or clean up
Controls for current task: Controls present but weakened or incomplete
FRAGILE SURFACES AND VOIDS
Management: Marked or signposted only
CONTROL OF RISK
Partly controlled, gaps present
OVERLAPPING DUTIES
Responsibility: Named person, workers did not know who
Monitoring of other trades: Arrangements described, no evidence of checking
Supervision present: Yes
WORKER UNDERSTANDING
PCBU workers: Some understanding, gaps present
Other businesses: No workers available to speak to
ACTION TAKEN
Verbal direction; guidance shared
Guidance: Working at height general guidance
INSPECTOR NOTE
[free text]
```
The advantage Simon identified: the inspector has to write this up anyway. If the tool produces something they can paste straight in, the tool saves them work rather than adding to it. That is the adoption argument.
