---
name: contract-change-proposal
description: Drafts or checks a proposal to change employees' terms and conditions by agreement under UK law, such as a shift pattern, hours, a pay premium, an allowance or a benefit, with the business case, alternatives considered, what's offered in return, the consultation route and what happens if people say no, written for the Employment Rights Act 2025 fire and rehire rules due from January 2027. Use when an HR business partner asks to change contracts, vary terms and conditions, propose a new shift pattern or rota, harmonise terms across sites, cut a premium or allowance, write a contract variation proposal, or check a proposal for fire and rehire risk.
---

# Contract Change Proposal

Produces the proposal a business puts to employees and their representatives when it wants to change terms by agreement: what changes, why, what else was considered, what's offered in return, how consultation will work and what happens if people don't agree. Or checks a proposal someone has already drafted. It builds the case for agreement, which is the route to plan for once the 2027 fire and rehire rules apply.

## When to use

- "We want to move the night shift from 12-hour to 8-hour shifts. How do we propose it?"
- "Draft a proposal to harmonise sick pay across the three depots."
- "Ops want to cut the night premium. What do we need to show?"
- "Check this contract change paper for fire and rehire risk."
- "What happens after January 2027 if people won't sign the new terms?"

Wrong tool for redundancies (use Consultation Plan) or for a policy change that touches no contractual term. Any plan to dismiss people who refuse is out of scope: take legal advice.

## Inputs

Ask once for anything missing. Defaults in brackets.

1. **Essential:** the term to change: what it says now, what you propose, and where it comes from (the contract, a handbook incorporated into it, a collective agreement, or custom and practice).
2. **Essential:** the business reason, with the evidence: costs, service data, absence rates, customer requirements.
3. Who's affected, by role, site and shift, with headcounts, and whether a union is recognised for them. [to check; if a union is recognised, collective bargaining comes first]
4. Alternatives already looked at. [none yet; Claude will set out options to test]
5. What could be offered in return, and the proposed start date. [a transition period and a one-off payment, as placeholders]

Never ask for names, health details, protected characteristics or anyone's personal circumstances. If someone can't work a new pattern because of their own situation, that's heard in a one-to-one, outside this document.

## Steps

1. Read what the user has given, including any attached contract, collective agreement or paper. If they've given an existing proposal, this is a check job: run the Quality checks on it, list every problem with where it sits and why it matters, then write a corrected proposal.
2. Ask for missing essentials in one message, five questions at most, with the defaults shown. If they say "just draft it", use the defaults and list them as assumptions.
3. Classify each term. Is it contractual, and where does it come from? Is it a restricted variation under the Employment Rights Act 2025, meaning a change to pay, hours, benefits or a similar term as the Act and its regulations define them? Restricted variations are where the January 2027 rules bite hardest. Mark anything unclear "check with legal".
4. Write the business case from the user's evidence: the problem, what it costs or affects, and how the change solves it. Use the user's figures and leave gaps as placeholders. If the user says the business is in severe financial difficulty, ask for the evidence (a threat to the business carrying on as a going concern, lender or auditor concerns, the cash forecast) and flag it for legal advice. Saving money or improving service is a fair reason to seek agreement; the exception needs evidence that the business itself is at risk.
5. Set out at least two alternatives, each with its cost, its effect and why it was kept or rejected: a smaller change, a phased change, volunteers first, new terms for new starters only, or fixing the problem another way. A reader should see that the business genuinely looked.
6. Set out what's offered: a lead-in period before the change, pay protection for a set time, a one-off payment, a choice of patterns, or a trial with a review date. Never tie a payment to a signing deadline backed by the threat of dismissal.
7. Plan the consultation. Where a union is recognised for the affected grades, or the term comes from a collective agreement, start with collective bargaining through that union. Then hold individual meetings with everyone affected, with time to consider and to take advice, and a companion allowed. Share the information early. Follow the statutory Code of Practice on Dismissal and Re-engagement, in force since July 2024: consult in good faith for as long as is reasonable, look at alternatives, and never raise dismissal to pressure people into agreeing.
8. Write "If people don't agree". Keep talking; revisit the proposal and the offer; reconsider the alternatives; let people who decline stay on their current terms where the business can; take legal advice before any further step. Never plan dismissal and re-engagement, or dismissal and replacement on the new terms. From January 2027, dismissing someone for refusing a restricted variation is automatically unfair unless the employer faces financial difficulties that threaten its ability to carry on and could not reasonably have avoided the change. Before then, proposing to dismiss 20 or more people at one site for refusing new terms already triggers collective consultation duties.
9. Plan how agreement is recorded: a signed individual agreement or an agreed collective agreement, then a written statement of the change to each employee by the day it takes effect at the latest (check the current rule on GOV.UK). Never treat silence or "working under protest" as agreement.
10. Add the fairness check: could the change fall harder on one group, such as night workers or part-time staff? Recommend HR runs an equality impact assessment on its own aggregate data, outside this chat, and records the result in the proposal.
11. Add the commencement check: the user confirms the commencement date of the fire and rehire provisions on GOV.UK, as dates move with secondary legislation, and records legal advice before the proposal goes out.
12. Run the Quality checks and fix what fails.
13. Present the proposal, then **Assumptions** and **Check before you use it** (where each term sits in the contract, whether the collective agreement is incorporated, union recognition, the commencement date, the figures from finance).
14. Offer a .docx, a letter version for employees, or the Employee FAQ or Manager Briefing Pack skill next.

## Output format

**Contract change proposal: [change name]**
Prepared by [role], [date]. Status: draft for consultation with [union or representatives].

1. **What we propose to change**
   | Term | Now | Proposed | Source of the term | Restricted variation? |
2. **Why**: the problem, the evidence, how the change helps. [figures from the user]
3. **Who's affected**
   | Group (role, site, shift) | Headcount | Union recognised? | What changes for them |
4. **Alternatives considered**
   | Option | Cost | Effect | Kept or rejected, and why |
5. **What we're offering**: lead-in period, pay protection, payment, choice, trial and review date.
6. **How we'll consult**: collective stage, individual meetings, dated timeline, how to raise concerns.
7. **If people don't agree**: the steps the business will take. No dismissal is planned.
8. **Recording agreement**: method, and the date of each written statement.
9. **Fairness and legal checks**: equality impact assessment owner and date; commencement date confirmed on GOV.UK on [date]; legal advice from [adviser] on [date].

Three pages at most.

## Try it

`examples/larkspur-night-shift-proposal.md` is a draft proposal from Larkspur Freight, a fictional 600-person logistics firm, to change the night-shift pattern and premium at its Northampton depot, with problems planted in it. When the user says "try it", "show me" or "use the example", read that file, run the check job on it and list every problem you find before rewriting the proposal. The answers are in `sample-data/answer-key.md` in the pack's GitHub repo (github.com/JordzPope/claude-skills-hr-business-partners), outside this skill, so the user can check your work. Use the example's facts only for this; never carry them into a draft of the user's own case.

## Quality checks

- Every term to change shows what it says now, the proposal, where the term comes from and whether it's a restricted variation.
- The business case rests on the user's evidence, and any reliance on the severe financial difficulty exception is backed by evidence of a threat to the business carrying on, with legal sign-off.
- At least two alternatives are set out, each with a cost and a reason it was kept or rejected.
- Where a union is recognised for the affected grades or the term comes from a collective agreement, consultation starts with that union, and every affected employee also gets an individual meeting.
- Nothing plans, threatens or implies dismissal and re-engagement, or dismissal and replacement, for people who don't agree.
- Agreement is recorded in writing, with a written statement of the change by the day it takes effect.
- The proposal records the commencement date check on GOV.UK and the legal advice taken.

## Guardrails

- The one rule for this pack: Claude drafts and checks the paperwork. A person hears the employee out and makes every decision about them. This proposal makes the case for agreement. Whether to go ahead, and anything about an individual who says no, is decided by people after hearing them out and taking legal advice.
- Personal data: roles, sites, shifts and headcounts only. Follow your organisation's AI policy, and keep individual reasons for refusing out of this document.
- Fairness: apply the same terms and the same offer to everyone in a group. Never infer or mention protected characteristics. Check the wording for anything that pressures or singles people out, and run the equality impact assessment on aggregate data.
- Law: the Employment Rights Act 2025 fire and rehire provisions (expected January 2027), the Code of Practice on Dismissal and Re-engagement, the Employment Rights Act 1996, GOV.UK and Acas guidance on changing an employment contract. Check the commencement date and the current versions. This is a draft, never legal advice; take legal advice before any proposal goes out.
- No invented facts: figures, dates, terms and offers come from the user or stay as placeholders.
