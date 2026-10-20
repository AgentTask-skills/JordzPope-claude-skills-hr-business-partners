---
name: succession-plan
description: Drafts or checks a role-based succession plan for a business area's critical roles, showing emergency cover, ready-now and ready-later successors chosen by leaders, the evidence behind each nomination, the gaps to close and the actions, and flags single points of failure. Use when an HR business partner or leader asks for a succession plan, succession planning for key roles, a critical roles list, bench strength or cover analysis, a replacement or continuity plan, or a check of an existing succession plan before it goes to the board.
---

# Succession Plan

Produces a role-based succession plan for one business area: the critical roles, emergency, ready-now and ready-later cover for each, the evidence behind every nomination and the gaps still to close. Or checks a plan someone has already written, finding the single points of failure and the nominations with nothing behind them before the board does.

## When to use

- "The board wants a succession plan for our depot GM roles. Where do I start?"
- "Which of our roles are critical, and who covers them?"
- "Check this succession plan before it goes to the exec."
- "Turn the outcome of last week's talent review into cover for each key role."
- "If our transport manager left tomorrow, who'd step in?"

Wrong tool for choosing successors or promoting anyone: leaders choose, and appointments go through your selection process. For the meeting where leaders discuss people, use Talent Review Prep.

## Inputs

Ask once for anything missing. Defaults in brackets.

1. **Essential:** the business area and the roles to consider, or a structure chart. [every role reporting to the area leader, plus any role that needs a licence or qualification]
2. **Essential:** the people leaders propose for each role, by initials or employee number, with the evidence for each. [none yet: Claude builds the role analysis and leaves the cover for leaders to fill]
3. Readiness definitions. [emergency cover: acts up from day one; ready now: could take the role within 3 months with normal support; ready later: 1 to 3 years with development]
4. What makes a role critical. [a vacancy would disrupt the operation within 4 weeks, or the role needs a licence, qualification or knowledge that only one or two people hold, or hiring externally takes more than 3 months]
5. Owner and review date. [the HR business partner; every 12 months, and whenever someone in a critical role or named as cover leaves]

Never ask for names, ages, dates of birth, health, family plans or retirement intentions. Vacancy risk comes from the role itself (a single licence holder, a hard-to-fill skill) or from facts the person has shared and agreed can be planned for, such as a resignation, a fixed-term end date or a retirement date they have given.

## Steps

1. Read what the user has given, including any structure chart, talent review outcome or existing plan. If they've given an existing plan, this is a check job: run the Quality checks on it, list each problem with the role it sits under and why it matters, then write a corrected plan.
2. Ask for missing essentials in one message, five questions at most, with the defaults shown. If the user says "just draft it", use the defaults and list them as assumptions.
3. Test each role against the critical-role criteria and write one line on why it qualifies. Keep the list short enough to keep up to date: drop roles a normal recruitment could fill without disruption. Add any role the criteria catch that the user missed, such as a role a licence or a legal duty depends on.
4. For each critical role, write three to five role needs: what a successor must be able to do, hold or know (licences, qualifications, budgets, relationships, systems). Take them from the role profile where there is one. These are the yardstick for every gap.
5. Set out the cover in three tiers: emergency, ready now, ready later. Use only the people leaders have named. Where no one is named, write "[to be named by leader role]". Claude never suggests a person.
6. Check every nomination's evidence against the role needs: acting-up periods, results with dates, development completed, qualifications held. Where a nomination rests on opinion ("natural leader", "good attitude", "one of us"), mark it "evidence needed" and ask leaders for the facts behind it. Name each gap against a role need ("has not yet set a depot budget"), and replace vague gaps such as "needs more experience" with a specific one or a placeholder.
7. Run the single-points-of-failure check and list every hit:
   - a critical role with no emergency cover, or with no successor at either tier and no dated action to build one;
   - one person named as cover for more than one critical role (they can fill one role at a time, so count them once and say which role they'd take);
   - a successor whose own role has no cover, so a move opens a new gap;
   - a licence, qualification, system or key relationship held by only one person;
   - all cover for a role drawn from one site, shift or team when the role spans more.
   For each, write an action with an owner and a date: develop someone, document the knowledge, line up interim or external cover.
8. Check every vacancy-risk statement. Keep risks that come from the role or from facts the person has shared. Remove any risk inferred from age, health, pregnancy, family or length of service, and say why: the UK has no default retirement age, and acting on an assumption about someone's age risks age discrimination.
9. Write a development action for each gap, using the 70-20-10 mix as a prompt (stretch work or acting up, coaching or shadowing, formal training), each with an owner and a date.
10. Add the notes for leaders: being named is no promise of a role; vacancies are filled through the normal selection process, open to everyone eligible; nominees hear about their development from their manager in a development conversation; access to the plan is limited to [roles].
11. Run the Quality checks below and fix what fails.
12. Present the plan, then **Assumptions** and **Check before you use it**: each role's needs against the role profile, the evidence behind each nomination, any licence or qualification rules with the body that sets them, and who may see the plan.
13. Offer a .docx, a one-page summary for the board, Talent Review Prep for the next review, or the Development Conversation Guide for nominees' managers.

## Output format

**Succession plan: [business area], [date]**
Owner: [role]. Agreed by: [leadership team]. Next review: [date].
Readiness: emergency cover = [definition]; ready now = [definition]; ready later = [definition].

1. **Critical roles**
   | Role | Why it's critical | Role needs (3 to 5) | Vacancy risk (from the role or shared facts only) |
2. **Cover by role**: one table per critical role.
   | Tier | Person (initials or number, named by [leader role]) | Evidence against the role needs, with dates | Gap | Action, owner, date |
   Rows: emergency, ready now, ready later. External option: [interim, agency or external hire, with lead time].
3. **Single points of failure**
   | Risk | Role or person | Why it matters | Action | Owner | Date |
4. **Cover summary**
   | Role | Emergency | Ready now | Ready later | Cover status (covered, thin, uncovered) |
   Each person appears once in the ready-now column.
5. **Development actions**
   | Person | Gap | Action (70-20-10 type) | Owner | Due |
6. **Notes for leaders**: no promise of a role, selection process, how nominees hear, who sees the plan.

Three pages at most for up to ten critical roles.

## Try it

`examples/larkspur-succession-plan-draft.md` is a draft succession plan for depot operations at Larkspur Freight, a fictional 600-person logistics firm, with problems planted in it. When the user says "try it", "show me" or "use the example", read that file, run the check job on it and list every problem you find before rewriting the plan. The answers are in `sample-data/answer-key.md` in the pack's GitHub repo (github.com/JordzPope/claude-skills-hr-business-partners), outside this skill, so the user can check your work. Use the example's facts only for this; never carry them into a draft of the user's own case.

## Quality checks

- Every critical role has a one-line reason that meets the stated criteria, and three to five role needs.
- Every critical role has emergency cover and a successor at one tier or more, or a dated action with an owner to create one.
- Each person is named as ready-now cover for one critical role at most, or the overlap is listed as a single point of failure with an action.
- Every nomination cites dated evidence against the role needs; none rests on opinion alone.
- Every gap names a specific role need and has an action with an owner and a date.
- No vacancy risk is inferred from age, health, pregnancy, family or any other protected characteristic.
- People appear as initials or employee numbers only, and every person in the plan was put forward by a leader.

## Guardrails

- The one rule for this pack: Claude drafts and checks the paperwork; a person hears the employee out and makes every decision about them. In this plan, leaders decide who is named and appointments go through your selection process. Claude never proposes a successor.
- Work with initials or employee numbers. Follow your organisation's AI policy before pasting talent data, and keep health, family and age details out of the plan.
- A succession plan decides who gets acting-up chances, development and a path to promotion. Apply the same evidence test to every nominee, never infer or mention protected characteristics, and say so when cover comes from a narrow pool (one site, one shift, full-time staff only).
- The Equality Act 2010 covers access to promotion, training and transfer, including on grounds of age. See Acas guidance on age discrimination and on discrimination, and GOV.UK; the plan is personal data under UK GDPR, so see the ICO too. Check the current versions. This is a draft plan, never legal advice.
- Evidence, dates, role needs and licence rules come from the user or stay as placeholders.
