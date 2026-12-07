# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** B1 one click compliance checklist
- **My finalized Must-Haves (after overriding the AI):** M1 - Automatically pre-fill compliance fields using available, reliable fleet, driver and route data.
M2 - Consolidate mandatory compliance checks into a single reviewable form.
M3 - Allow coordinators to correct inaccurate or missing information directly within the form.
M4 - Validate mandatory compliance requirements before submission.
M5 - Enable one-click submission of a valid, reviewed checklist.
- **What I demoted from Must → Should/Won’t, and why:** M6 - Persist the completed checklist and display immediate success or failure feedback. It's a should have for 'prevention', but the user can still reach their goal without it.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** A vague brief might say, “Make compliance faster with a one-click checklist,” leaving engineers to interpret whether checks should be automatically completed, removed or bypassed.

Your PRD explicitly defines that:
- Pre-filled information must originate from existing source data.
- Mandatory safety checks require human verification.
- Invalid or incomplete submissions must be blocked.
- Completion time must decrease from 14.6 minutes to five minutes or less, while protecting Manager Compliance CSAT at ≥3.9/5.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** The initial requirements assumed that existing fleet, driver and route information would be available and accurate. Walking through the proposed prototype exposed an unanswered question: what happens when that information is missing, outdated or incorrect?
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://github.com/MSteadieseifi/ProSchoolExercise/blob/main/04-roadmap/routelogic-velocity-prototype.html
