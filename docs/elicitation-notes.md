# Elicitation Interview Guide

A thirty-minute script for the one conversation Milestone 3 requires. Print it,
fill it in by hand, then transcribe the notes into your repository the same day.
Memory decays faster than you think it does.

---

## Before you sit down

- **Pick a real human** who has the problem. Not a classmate being polite. Not you.
- **Say the boundary out loud:** "I am not going to build everything you say. I am
  trying to understand what actually happens today." This buys you honest answers
  instead of a wish list.
- **Bring nothing to show.** A prototype turns an interview into a review. Later.
- **Record the date.** A requirement without a date is a rumor.

**Interviewee:** Katie  **Role:** Regular gym-goer
**Date:** 11-17-2026  **Duration:** 35mins  **Consent to quote (y/n):** Y

---

## The eight questions

Ask them in this order. The order matters: present tense before future tense,
behavior before opinion.

1. **"Walk me through the last time you did this. Start from the beginning."**
   You want the *episode*, not the summary. Interrupt only to ask "and then what?"
   - First, research different workouts/training for what she wants to improve on, ex. core strength **F**
   - Next, pick a small number of sets and reps for each exercise that she feels she is comfortable starting with **F**
   - Writes down list of each exercise and picked reps and sets for each exercise in the notes app on her phone **F**
   - If able to push past those sets/reps while working out, mark that down in her notes app, edit current note to new goals **F**

2. **"What did you use to do it?"**
   A spreadsheet, a whiteboard, a group chat, a paper list, nothing. Whatever it
   is, that is your competition and your data model.
   - Notes app on her phone, research on her phone for potential exercises **F**

3. **"Where did that go wrong the last time?"**
   Failures are specific; satisfaction is vague. This question produces requirements.
   - Notes app seemingly deleted/lost the file she had with her workout plan, couldn't remember how many sets/reps she had worked up to for that exercise **F**
   - Got very frustrated that the progress she had been keeping track of through that note was gone and she had to try and remember/reconstruct where she was from her mind instead **O**

4. **"What did you do when it went wrong?"**
   The workaround is a feature request wearing a disguise.
   - Recreated the note that contained the workout file while filling in what she could remember or guessing where she thought she was at for each exercise **F**

5. **"How often does this happen? How long does it take?"**
   Numbers. Push for a number even if it is a guess, then write "estimated."
   - Has lost access to one of the workout plans at least 3 times over the around 2 1/2 years she has been working out **F**
   - Takes about 10-15 minutes of research to try to reconstruct the same or similar workout to replace the one that was lost and attempting to remember the sets/reps numbers for the exercise that was deleted **F**

6. **"Who else touches this?"**
   You have just found a stakeholder you had not listed.
   - She was the only one affected, goes to the gym on her own so she is the only one following that workout plan **F**

7. **"If this problem disappeared tomorrow, what would change about your day?"**
   The answer is the rationale line for half your requirements.
   - She would have a more reliable way to keep track of and store her workout plans **W**

8. **"What is the part I have not asked about?"**
   Ask it. Then be quiet for a full ten seconds. The silence does the work.
   - She's not willing to try any sort of solution to the problem that is expensive, wants a free or cheap solution or would otherwise continue to use her current system **W**
   - Overall thoughts: "It would be more helpful to have a cheap solution to track and plan my workouts and keep track of my progress." **W**

---
## Three assumptions that are now wrong

1. **Progress over time was being documented through her current method** - I thought that she was updating the note     with new information each time while retaining the older workout plans rather that overwriting the workout plan every time
2. **Researching workout plans was more time consuming than creating them** - For my interviewee, who is a casual gym goer, research does not take a large chunk of her time and she usually follows plans that she finds on the Internet for a certain muscle group rather than building workouts from scratch
3. **The most frustration would come from the difficulty in tracking progress over time** - Instead, the most frustration she had was from the lack of reliability of her notes app to actually store her current workout plans and allow her to access them whenever she needed them

---

## Questions to avoid, and why

| Do not ask | Why | Ask instead |
|---|---|---|
| "Would you use an app that…?" | Everyone says yes to a hypothetical. | "What do you do today?" |
| "Do you want feature X?" | You have handed them your design to rubber-stamp. | "Where does it go wrong?" |
| "How should this work?" | You are outsourcing the job you are being graded on. | "What has to be true for this to be worth opening?" |
| "Is this important?" | Every feature is important in the abstract. | "If you could only have one of these two, which?" |

---

## After the interview — same day, within an hour

- [ ] Transcribe raw notes. Do not clean them up yet; keep the words they used.
- [ ] Mark every sentence as **F** (a fact about today), **W** (a want), or **O** (an opinion).
      Facts become requirements first. Wants get triaged. Opinions get a rationale line.
- [ ] Circle every noun they used more than twice. Those nouns are your data model.
- [ ] Write down the three things you assumed before the interview that are now wrong.
- [ ] Add one row to the Open Questions table for anything you could not answer.
- [ ] Commit the notes with a dated message.

---
