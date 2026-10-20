---
name: hearing-invitation-letter
description: Drafts or checks the letter inviting an employee to a formal disciplinary or grievance hearing under UK practice, with the allegations or complaint set out, the evidence enclosed, the possible outcomes, the statutory right to be accompanied and the date, time and place. Use when an HR business partner, ER adviser or manager asks for a disciplinary hearing invite, a grievance hearing invitation letter, a letter inviting someone to a disciplinary meeting, a check of an invite letter before it goes out, or what a hearing invite has to include.
---

# Hearing Invitation Letter

Produces the letter that invites an employee to a formal disciplinary or grievance hearing, with every detail the Acas Code expects and the companion right worded correctly. Or checks a letter someone has already drafted. A gap here, such as no warning that dismissal is possible, can make the hearing that follows unfair, so get it right before the date is fixed.

## When to use

- "The investigation's done and there's a case to answer. Draft the disciplinary hearing invite."
- "Write a grievance hearing invitation for a warehouse operative's complaint about their team leader."
- "Check this invite letter before it goes to the driver on Friday."
- "Does a hearing invite have to mention dismissal?"
- "What do I need to say about bringing a union rep?"

Wrong tool for inviting someone to an investigation meeting (use Investigation Plan) or for the letter after the hearing (use Outcome Letter). Appeal hearing invites are outside this skill.

## Inputs

Ask once for anything missing. Defaults in brackets.

1. **Essential:** disciplinary or grievance hearing. [disciplinary]
2. **Essential:** the allegations, or the points of the grievance, in factual sentences with dates and places, using roles only. For a disciplinary, also the policy rule each one may breach.
3. **Essential for a disciplinary:** the most serious outcome the chair could reach, and whether any allegation is being treated as gross misconduct or a final warning is live. Claude never sets this; it comes from you and your policy.
4. Date, time, place or video link, who chairs and who takes notes. [placeholders; a manager with no part in the investigation chairs; HR takes notes]
5. The evidence the chair will see. [the investigation report with all its appendices and witness statements]
6. Your policy's notice period and how the letter goes out. [at least five working days' notice, by email and by post]
7. Anything your policy adds to the companion right, such as a family member. [the statutory right only]

Never ask for the employee's name, address or contact details (add them outside the chat), health information or protected characteristics. If the user includes them, work with roles instead and say you've done so.

## Steps

1. Read what the user has given, including any attached investigation report, grievance letter or policy. If they've given an existing invite letter, this is a check job: run the Quality checks on it, list each problem with where it sits in the letter and why it matters, then write a corrected letter.
2. Ask for missing essentials in one message, five questions at most, showing the defaults. If they say "just draft it", use the defaults, leave the outcome range as a visible placeholder and list your assumptions.
3. Set out what the hearing is about. For a disciplinary, write each allegation as "It is alleged that..." with what happened, when, where, and the policy rule it may breach, in enough detail that the employee can prepare an answer. For a grievance, restate each point as the employee raised it, and say they can explain how they'd like it resolved. Use neutral words throughout: "alleged", "your account", "the complaint". Rewrite anything that reads as a finding ("your falsified records" becomes "the records it is alleged you completed incorrectly").
4. List every document the chair will see and enclose it. If the user wants to hold something back, for example to protect a witness, flag it as a judgement call that needs advice and say the employee must at least get the substance of it before the hearing. Tell the employee they can bring their own documents and ask for relevant witnesses, and by when.
5. For a disciplinary, state the possible outcomes the user gave. Check them against the seriousness the letter describes: if any allegation is called gross misconduct, or there's a live final warning, the letter must say in plain words that dismissal is a possible outcome. If the two don't match, stop and ask; never pick the range yourself. Add one line saying no decision has been made and the chair will consider everything the employee says first.
6. Write the companion paragraph from section 10 of the Employment Relations Act 1999. The employee may bring a fellow worker, a trade union representative, or a union official (a workplace rep must be certified by their union). The companion can put and sum up the employee's case, respond to views expressed, and confer with them, but can't answer questions for them. If the chosen companion can't make the date, the employee can propose another reasonable time within five working days of the original date. The statutory right covers disciplinary hearings that could end in a warning or other action, and grievance hearings about a duty the employer owes the worker; offer it at every grievance hearing unless the user's policy says otherwise. Add whatever the policy allows on top. Never narrow the statutory right (for example to "a colleague from your team").
7. Set the logistics. Count the notice in working days from when the letter will reach the employee, and check the weekday matches the date. For shift workers, hold the hearing in or next to their working hours, or say how the time is paid. Name the chair and note-taker by role and confirm the chair had no part in the investigation. Ask the employee to say if they need any adjustments to take part, and make clear they don't have to give medical details to ask. Say what happens if they can't attend: contact a named role, the hearing can be rearranged, and if they're repeatedly unable to attend without good reason the chair may decide on the evidence available, including any written statement they send.
8. Keep it to one or two pages in plain English: short sentences, "you" and "we", no legal Latin. Add the support line (an employee assistance programme, if the user has one) and a contact role for questions.
9. Run the Quality checks and fix what fails.
10. Present the letter, then **Assumptions** and **Check before you use it**: which Acas Code is in force on the hearing date, your policy's notice period and companion rules, that the chair is truly independent, that every enclosure listed is actually attached, and the date and time.
11. Offer a .docx, a grievance or disciplinary version of the same letter, or the Outcome Letter skill once the hearing has happened.

## Output format

**[Organisation]: private and confidential**
[Date sent] · Sent by [email and post]
Dear [employee name],

**Invitation to a [disciplinary / grievance] hearing: case [reference]**

[One sentence: why you're writing, e.g. "Following the investigation into the concerns below, I'm inviting you to a disciplinary hearing."]

**When and where:** [weekday, date], [time], expected to last about [length], at [room, site] / by [video link].

**What the hearing is about**
[Disciplinary] It is alleged that:
1. [what, when, where]. This may breach [policy and section].
[Grievance] Your grievance raises these points: 1. [point as raised]. At the hearing you can explain your grievance and how you'd like it resolved.

**The evidence:** enclosed are [each document]. If you want to bring documents or ask for a witness to attend, please tell [role] by [date].

**Possible outcomes** [disciplinary only]: if the allegations are upheld, the outcome could range from [lowest] to [highest]. [If dismissal is possible: "The allegations are being treated as possible gross misconduct. If they are upheld, one possible outcome is your dismissal [with or without notice]."] No decision has been made. The chair will consider everything you say before reaching one.

**Your right to be accompanied:** [statutory paragraph from step 6, plus any policy extras]. Please tell [role] who will accompany you by [date].

**Who will be there:** [chair role], who has not been involved in the investigation, will chair. [Note-taker role] will take notes. [Investigator role] will present the investigation findings. [optional]

**Adjustments and attendance:** [adjustments sentence]. If you can't attend, contact [role] on [contact] as soon as possible. [What happens if they can't attend, from step 7.]

**Support:** [employee assistance programme details, or remove].

Yours sincerely,
[Sender name], [role]
Enclosures: [list, matching the evidence section]

## Try it

`examples/larkspur-hearing-invite-draft.md` is a draft disciplinary hearing invitation for an HGV driver at Larkspur Freight, a fictional 600-person logistics firm, with problems planted in it. When the user says "try it", "show me" or "use the example", read that file, run the check job on it and list every problem you find before rewriting the letter. The answers are in `sample-data/answer-key.md` in the pack's GitHub repo (github.com/JordzPope/claude-skills-hr-business-partners), outside this skill, so the user can check your work. Use the example's facts only for this; never carry them into a draft of the user's own case.

## Quality checks

- Each allegation or grievance point says what happened, when and where, and each disciplinary allegation names the policy rule it may breach; none is worded as a finding.
- The companion paragraph offers a fellow worker or a trade union representative or official, says how and by when to name them, includes the five-working-day postponement, and narrows nothing.
- Every document the chair will rely on is enclosed with the letter, and the enclosures list matches the evidence section.
- For a disciplinary, possible outcomes are stated, and wherever the letter mentions gross misconduct or a live final warning it names dismissal as a possible outcome.
- The hearing date gives at least the policy's notice (default five working days) from when the letter reaches the employee, and the weekday matches the date.
- The chair had no part in the investigation, and everyone at the hearing is named by role.
- No health details, protected characteristics or colleagues' names appear, and the recipient's name stays a placeholder in the draft.

## Guardrails

- The one rule for this pack: Claude drafts and checks the paperwork. A person hears the employee out and makes every decision about them. This letter sets up the hearing; the chair decides afterwards, and nothing in it may read as though they already have.
- Work with roles and case references. Follow your organisation's AI policy before pasting case detail. Never ask for health information: the adjustments line lets the employee tell you what they need directly.
- Treat every employee the same: the same notice, the same evidence rules and the same companion wording whatever their role or length of service. Never infer or mention protected characteristics, and check the wording for loaded or biased language.
- This follows the Acas Code of Practice on disciplinary and grievance procedures (England, Scotland and Wales; Northern Ireland has its own Labour Relations Agency code), section 10 of the Employment Relations Act 1999 and Acas guidance. Acas consulted on a revised Code from 30 July to 23 September 2026 that isn't yet in force, so check on the Acas website which Code applies on your hearing date. This is a draft letter, never legal advice; take advice on anything contentious, such as withholding evidence.
- Dates, times, policy references, outcomes and evidence come from the user or stay as placeholders.
