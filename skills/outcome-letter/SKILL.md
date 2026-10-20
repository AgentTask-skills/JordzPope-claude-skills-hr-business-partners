---
name: outcome-letter
description: Drafts or checks a disciplinary or grievance outcome letter under UK practice, written from the decision the hearing chair has already made, with a finding and reasons on each point, the outcome, and the right of appeal with a deadline and who to send it to. Use when an HR business partner, ER adviser or hearing manager asks for a disciplinary outcome letter, a grievance outcome letter, a written warning letter after a hearing, a dismissal letter following a disciplinary hearing, a letter confirming the hearing decision, or a check of an outcome letter before it is sent.
---

# Outcome Letter

Turns the chair's decision notes into a clear, neutral outcome letter for a disciplinary or grievance hearing, with a finding and reasons on every point and an appeal route the employee can actually use. Or checks a letter someone has drafted against those notes. The chair decides; this skill writes the decision down so the employee can understand it and, if they disagree, appeal.

## When to use

- "The chair has decided on a final written warning. Here are their notes, write the outcome letter."
- "Draft the grievance outcome: one point partly upheld, one not upheld."
- "Check this outcome letter against the chair's notes before it goes out."
- "What does a dismissal letter after a disciplinary hearing need to say?"
- "Write up the hearing decision for the operative's grievance."

Wrong tool for deciding the outcome, which belongs to the chair, or for responding to an appeal. For the letter before the hearing, use Hearing Invitation Letter.

## Inputs

Ask once for anything missing. Defaults in brackets.

1. **Essential:** the chair's decision on each allegation or grievance point (for example upheld, partly upheld, not upheld) and the reasons they gave, ideally as their notes. Claude never supplies these.
2. **Essential:** the outcome the chair chose. For a warning: its level, how long it stays live and the improvement expected. For a dismissal: the termination date and notice. For a grievance: the actions the organisation will take.
3. Disciplinary or grievance, and the case reference. [read from the notes]
4. The appeal route: deadline, who to send it to and how. [within five working days of receiving the letter, in writing with the grounds, to a manager not involved so far]
5. Hearing date, chair and attendees by role, and what the employee said at the hearing that the chair considered. [read from the notes; otherwise placeholders]
6. The hearing invitation letter, so the points match. [optional]

Never ask for the employee's name or contact details, health information or protected characteristics. If the user includes them, work with roles instead and say you've done so.

## Steps

1. Read what the user has given: chair's notes, hearing notes, the invitation letter, any policy. If they've given an existing outcome letter, this is a check job: run the Quality checks, comparing the letter line by line with the chair's notes, list each problem with where it sits and why it matters, then write a corrected letter. If there are no chair's notes, check everything else and say you can't confirm the findings match the decision until you see them.
2. Ask for missing essentials in one message, showing the defaults. If they say "just draft it", draft with visible gaps for every missing finding, reason or outcome, and list the assumptions.
3. Check the decision exists before writing a word of findings. Take the list of points from the invitation letter or the notes, and confirm the chair has given a finding and at least one reason for each one, plus an overall outcome. For every gap, write `[Chair's finding on this point: not yet provided]` (or the same for reasons or outcome) and tell the user which gaps remain. Never infer a decision from the evidence, the investigation report or what seems likely, and never suggest one, even when asked. If the user asks what the outcome should be, say it's the chair's decision and list the questions their notes still need to answer.
4. Write the findings, one numbered section per point, in the same order and wording as the invitation. Give the finding, then the chair's reasons in plain English: the evidence they relied on, what the employee said, and why the chair accepted or didn't accept it. Use only what's in the notes. If a reason rests on evidence the employee didn't see before or at the hearing, flag it to the user, because the employee had no chance to answer it.
5. Write the outcome. Follow the Acas Code on what each kind of outcome must say:
   - **Warning:** what the misconduct or performance issue was, the change expected and by when, how long the warning stays live, and what further misconduct could lead to (a final written warning should say it could lead to dismissal).
   - **Dismissal:** the reasons, the termination date, whether notice is worked, paid in lieu or, for gross misconduct, not given, and how final pay and company property will be handled, using the user's facts.
   - **No action:** say so plainly, and what happens to the case record under the policy.
   - **Grievance:** each action the organisation will take, with an owner by role and a date, and any requested remedy it won't provide, with the reason. Where a point concerns another employee, say only that the matter is being dealt with separately and in confidence. Never tell the complainant what action, if any, has been taken against someone else: that is the other person's personal data.
6. Write the appeal paragraph: the right to appeal, the deadline as a calendar date worked out from the date the letter is sent, the role to send it to and how (email or address placeholder), that it must be in writing with the grounds, that a manager not involved so far will hear it where possible, and that the employee can be accompanied at an appeal hearing.
7. Keep the tone neutral and the same whatever the finding: no comment on character or motive, no "disappointed", no praise or blame beyond the chair's reasons. Plain English, short paragraphs, two pages at most.
8. Run the Quality checks and fix what fails.
9. Present the letter, then **Assumptions** and **Check before you use it**: that the chair has read and agreed every finding and reason as worded, the appeal deadline and recipient against your policy, every date (termination, warning expiry, actions), notice and final pay figures from payroll for a dismissal, and which Acas Code is in force.
10. Offer a .docx for the chair to sign, or, for a grievance, a short note to the manager listing the actions they own.

## Output format

Use the template in `templates/outcome-letter.md`. It has one section for the hearing, one numbered section per finding, then the outcome, the appeal and support. Two pages at most.

## Try it

`examples/larkspur-grievance-outcome-draft.md` holds a grievance chair's decision notes and the draft outcome letter written from them, from Larkspur Freight, a fictional 600-person logistics firm, with problems planted in the letter. When the user says "try it", "show me" or "use the example", read that file, run the check job on the letter against the chair's notes and list every problem you find before rewriting it. The answers are in `sample-data/answer-key.md` in the pack's GitHub repo (github.com/JordzPope/claude-skills-hr-business-partners), outside this skill, so the user can check your work. Use the example's facts only for this; never carry them into a draft of the user's own case.

## Quality checks

- Every allegation or grievance point has a finding, and each finding matches the chair's notes exactly (a "partly upheld" never becomes "upheld").
- Every finding has at least one reason, and every reason, piece of evidence and comment in the letter appears in the chair's notes.
- The outcome states, as it applies: a warning's length and what further misconduct could lead to; a dismissal's termination date and notice; each grievance action with an owner role and a date.
- The appeal paragraph gives a calendar-date deadline, the role to send it to and how, and says the appeal must be in writing with the grounds.
- A grievance letter says nothing about any sanction or other action taken against another employee.
- No word judges the employee's character or motive, and the employee is never criticised for raising a concern.
- No health details, protected characteristics or colleagues' names appear; people are named by role, and the recipient's name stays a placeholder in the draft.

## Guardrails

- The one rule for this pack: Claude drafts and checks the paperwork. A person hears the employee out and makes every decision about them. The chair has made this decision; Claude writes it down without adding to it, softening it or suggesting it, and leaves a gap wherever the decision is missing.
- Work with roles and case references. Follow your organisation's AI policy before pasting hearing notes. Keep anything about third parties to what the recipient is entitled to know.
- Treat every employee the same: the same structure, tone and appeal rights whatever the finding or the person's role. Never infer or mention protected characteristics, and check the reasons apply the same standard the policy sets for everyone.
- This follows the Acas Code of Practice on disciplinary and grievance procedures (England, Scotland and Wales; Northern Ireland has its own Labour Relations Agency code) and Acas guidance. Acas consulted on a revised Code from 30 July to 23 September 2026 that isn't yet in force, so check on the Acas website which Code applies. This is a draft letter, never legal advice; take advice before sending a dismissal letter or anything contentious.
- Findings, reasons, outcomes, dates and amounts come from the chair's notes or the user, or stay as placeholders.
