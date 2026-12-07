# Software Requirements Specification — <Your Project Name>

<!--
COPY THIS FILE into your repository as docs/requirements.md and delete every
comment block as you fill it in. Keep the section numbering; the Week-16 rubric
and the Week-4 traceability matrix both key off it.
Requirement IDs are FR-<AREA>-<nn>. Assign an ID once and never reuse it.
Retire an ID by marking it Withdrawn; do not renumber.
-->

**Author:** Allie Moldenhauer  **Version:** 1.0  **Date:** 2026-11-17
**Status:** Draft | In review | Baselined

---

## 1. Purpose and Scope

One paragraph: what this system is for, who it serves, and what problem it removes.
    This system is meant for beginning to intermediate weightlifters who want to track their progress in the gym in a simplified and easy-to-use way. The application will be used to log and track workouts over time so that weightlifters can track their progress in the gym as they build strength and are able to lift heavier weights or achieve higher amounts of reps or sets. This system would remove the problem of having inconsistent or unreliable methods of planning and tracking workouts over time. 
One paragraph: what is explicitly *outside* the boundary of this release.
    This release will not suggest workout plans or aid with the research into different possible exercises to perform. This release will also not include any accounts or support across multiple platforms. This release will not include any AI features, including any AI coach or AI suggestions for improving or changing future workouts. 

## 2. Stakeholders and Personas

| Persona | Who they are | What they need from the system | Evidence they exist |
|---|---|---|---|
| <name, age, role> | <one sentence> | <one sentence> | <interview date / observation / artifact> |
| Katie, 19, regular gym-goer | Goes to the gym 3-4 times a week, tracks workouts using the notes app on her phone. | Needs a reliable way to keep track of what reps and sets to hit for each workout. | Interview 11-17-2026 |
| The next maintainer | Inherits the repository after the semester ends. | To understand the purpose and function of every feature in the repository. | The course materials and rubric. |

Include the maintainer who inherits this repository. They are a stakeholder.

## 3. Definitions

Define every term your requirements use in a project-specific sense. If a reader
could interpret a word two ways, it belongs here.

| Term | Definition in this document |
| Exercise | One specific type of exercise that is performed multiple times by the weightlifter and tracked through sets and reps |
| Workout | A collection of one or more exercises that are performed one after the other |

## 4. Assumptions and Dependencies

- **Assumption:** Weightlifters will track their workouts accurately every time they go through a workout — *If false:* Data will be flawed or incomplete, and the tracker will not be able to give an accurate view of workout progress to the weightlifter
- **Dependency:** Ability to run the finished application on my own Android phone — *If unavailable:* Find a way to run the application on my laptop instead

## 5. Functional Requirements

<!-- Repeat this block for every requirement. Group by area.
### FR-<AREA>-<nn> — <short imperative name>

**Priority:** Must | Should | Could | Won't (this release)
**Requirement:** <Actor> shall be able to <action> <object> <under what condition>.
**Rationale:** Why this exists, and which persona asked for it.
**Acceptance criteria:**
- Given <starting state>, when <the actor does this>, then <this observable thing is true>.
- Given <edge or failure case>, when <trigger>, then <defined behavior>.

**Source:** -->

### FR-INP-01 — Enter a workout

**Priority:** Must 
**Requirement:** The weightlifter shall be able to enter in a workout consisting of a list of specific exercises and save it as a workout that can be retrieved later.
**Rationale:** Necessary in order to track workouts, one of the first steps for Katie in tracking a workout as evidenced by interview. 
**Acceptance criteria:**
- Given a list of at least one or more exercises, when the weightlifter submits said list, then the list of stored workouts will update to include the new workout.
- Given a workout with no exercises, when the weightlifter attempts to submit that workout, then an error will display that the workout must include at least one exercise and the workout will not submit.

**Source:** Interview with Katie 11-17-2026

### FR-INP-02 — Enter exercise information

**Priority:** Must
**Requirement:** The weightlifter shall be able to enter and save the number of reps and weight used to complete the set of an exercise while tracking the workout they are completing. 
**Rationale:** Necessary in order to track workouts and improvements in said workouts over time by storing increases in reps or weight for an exercise. Replacement for Katie's current phone tracking system by storing the results of each exercise each time she goes to the gym rather than updating as she improves in her notes app. 
**Acceptance criteria:**
- Given the weightlifter is currently tracking a workout, when the weightlifter enters the reps and weight used for a set of an exercise, then the reps and weight will be recorded and the next set or exercise can then be recorded.
- Given no reps are entered for the set of the exercise, when the weightlifter attempts to save this information, then they will be prevented from saving and an error will appear detailing that the weightlifter must enter a number in for the amount of reps completed.

**Source:** Interview with Katie 11-17-2026

### FR-TRC-01 — Save exercise information

**Priority:** Must 
**Requirement:** The weightlifter shall be able to save the information associated with any exercise they complete if that exercise is included in the workouts previously entered by the weightlifter.
**Rationale:** In order to later access information about past workouts, this information will need to be saved. Katie specified the importance of workout information being saved in her interview. 
**Acceptance criteria:**
- Given the weighlifter enters information about the exercise they completed, when the weightlifter attempts to save that information, then the application will save the information for that exercise.
- Given the information cannot be saved due to an error in the application, when the weighlifter attempts to save that information, then a message will be presented that states that the attempt to save the information failed and to try at another time.

**Source:** Interview with Katie 11-17-2026

### FR-TRC-02 — View past exercise performance

**Priority:** Must 
**Requirement:** The weightlifter shall be able to view their past performance on any exercise included within any of their workouts, including viewing the past sets, reps and weight used and on what date the exercise was completed if there has been information previously put in for this exercise. 
**Rationale:** In order to track progress over time, the weightlifter would need to be able to see their past performance in order to comparee previous attempts at the exercise to their current progress in the exercise. 
**Acceptance criteria:**
- Given the weightlifter has tracked an exercise at least one time before, when the weightlifter goes to check their previous performance of that exercise, then they will be able to access a table detailing their past performance on that workout.
- Given the weightlifter has not tracked an exercise at least one time before, when the weightlifter goes to check their previous performance of that exercise, then no data will be displayed.
- Given the information about that exercise is for whatever reason unretrievable, when the weightlifter goes to check their previous performance of that exercise, then an error will display that the data is currently inaccessible and to check back at a later time. 

**Source:** Interview with Katie 11-17-2026

## 6. Non-Functional Requirements

## NFR-PER-01 - Time to load

**Priority:** Must
**Requirement:** Every screen within the application loads within 2 seconds of being navigated to on a mobile device with a cold cache. Measured by 20 loads in a simulated environment using development tools. 

## NFR-PER-02 - Time to display data

**Priority:** Should
**Requirement:** Within 2.5 seconds of requesting past exercise data to be displayed, up to 75 rows of previous exercise data will be displayed accurately with the correct layout. Measured by 20 loads in a simulated environment using development tools. 

## NFR-REL-01 - Data display

**Priority:** Must
**Requirement:** Upon request to display stored data, the application must either display the data or display an error message that clearly states the error that occured. Measured by tests of every possible failure mode. 

## NFR-SEC-01 - No secrets committed 

**Priority:** Must
**Requirement:** No secrets in any form will be a part of any commit to the project repository. Measured by secret scan run on every commit. 

## NFR-SEC-02 - Parameterized queries

**Priority:** Must
**Requirement:** Any user input that is included in any query against a database will be parameterized within the query. Measured by tests run against any place where user input is included in queries. 

## NFR-USE-01 - Time to create workout

**Priority:** Should
**Requirement:** Upon opening the application for the first time, a user should be able to create, build and save a new workout within 8 minutes. Measured by one observation session with someone who has not previously used the application or been involved with the process of building the application. 

## NFR-USE-02 - Time to input exercise data

**Priority:** Should
**Requirement:** Upon opening the application for the first time with a preloaded workout, a user should be able to track each of the sets completed for a workout within 5 minutes. Measured by one observation session with someone who has not previously used the application or been involved with the process of building the application. 

## NFR-PRI-01 - Deletion of data

**Priority:** Should
**Requirement:** If a user chooses to delete data about their previous exercise performance, the data will be deleted completely and will no longer be accessible within the application. Measured by a delete and query test. 

## NFR-ACC-01 - Visibility

**Priority:** Must
**Requirement:** Any displayed information within the application must have a text and background that meets or exceeds the 4.5:1 constrast ratio. Measured by an online constrast checker. 

## NFR-ACC-02 - Meaningful Section Labels

**Priority:** Must
**Requirement:** Every page and section of the application will have a header that describes the function or purpose of that section. Measured by post-design review. 

## NFR-ACC-03 - Meaningful Input Labels

**Priority:** Must
**Requirement:** Every place to input any kind of information within the application will have a meaningful label attached to that input. Measured by post-design review. 

## NFR-MAN-01 - Clean code run

**Priority:** Must
**Requirement:** A clean machine is able to run the application from clean code wtihin 10 minutes. Measured by a clean-machine test. 

## NFR-POR-01 - Run on OS

**Priority:** Must
**Requirement:** The application must be able to run within an Android OS environment. Measured by a test run on an actual Android OS device. 

## Data Inventory Table

| Data element | Why it is needed | Where it lives | How long it is kept | How a user gets rid of it |
| Exercise data | FR-TRC-02 | Within application data | Until application is deleted | Deleting the application |
| Workout structure | FR-INP-01 | Within application data | Until application is deleted | Deleting the application |


## 7. Out of Scope (the Won't-Have List)

Things a reasonable reader might expect and will not get in this release, each
with one line of reasoning. A short list here means you have not thought hard enough.

| Not building | Why not | Revisit when |
|---|---|---|
| Built-in workouts or suggestions for exercises to include in workouts | Interview with Katie revealed that for casual weighlifters, the intended audience for this application, research for exercises to complete takes a minimal amount of time | Evidence for significant demand is found |
| Suggestions for future goals for exercises | Feature would take more time to implement than my budget currently allows | After v1.0 release |
| Customizing options for viewing exercise data | Not reasonable to implement within the amount of time I currently have | After v1.0 release |
| Educational materials or AI-assisted coaching to aid with better understanding of exercises | Falls outside of the scope for a pure workout tracking application, and would require a significant amount of research in order to ensure accuracy of the information | Out of scope permanently |
| Sharing exercise data with other applications or other users | Demand for these features was not discovered, implementaton would take significantly more time than I have to spare | If significant demand is found |
| Ability to schedule workouts on different days | Not feasible with the amount of time I have, not found to be a demand through my research | After v1.0 release |

## 8. Open Questions

| # | Question | Who can answer it | Needed by |
|---|---|---|---|

## 9. Document Change Log

| Date | Version | Change | Reason |
|---|---|---|---|
| 2026-11-24 | 1.0 | Initial specification | Milestone 3 |

## 10. Constraints Table

| ID | Constraint | Source | What it rules out |
|---|---|---|---|
| CON-01 | Final submission must be complete by December 10th | Course | Any unnecessary features, including suggested future exercise goals, customization options, workout scheduling functionality etc. |
| CON-02 | One developer | Course | Any unnecessary features or additions that require a significant amount of extra time |
| CON-03 | No budget for paid services | Myself | Any paid services implemented within the application |
| CON-04 | Limited experience with building applications from end-to-end | Myself | Complex application builds or several different applications or services connected and included within the overall application |

## 11. Assumptions Table

| ID | Assumption | Owner | Verify by | If it is false |
|---|---|---|---|---|
| ASM-01 | There are free developer tools that will allow me to port my application from my laptop to my phone for testing purposes | me | 11/28/2026 | Demo from my laptop |
| ASM-02 | I will be able to tie together a backend database to store exercise data to a UI where users can input that data on an Android OS environment | me | 11/28/2026 | Construct a demo built off of my laptop instead |
| ASM-03 | Pulling up up to 75 past exercise records at one time is the maximum a potential user would want to actually pull up at once | me | 11/30/26 | Restructure correct data point after further research |

## 12. Dependencies Table

| ID | Dependency | Pinned | Failure mode | Fallback |
|---|---|---|---|---|

## 13. Obligations

**Chosen License:** MIT License