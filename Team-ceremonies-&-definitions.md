Our process takes inspiration from various Agile methods. We use [ZenHub](https://whitewater.ibm.com/tools/zenhub) to extend GitHub's built-in project management capabilities, so installing the extension is recommended in order to work along with us. 

**[Our Board]()**

## 🚒 Fire Drills 

Fire drills are work that one or more members of our team is tasked to do outside of our normal process (as laid out here). Fire drills have the potential to drain team productivity and happiness, so putting on our fire helmets and jumping in isn't always the best way of approaching them. In order to determine if we should work on this new work, the following three items should be asked and answered:

* **Are we responsible?**
* **How much time will it take?**
* **What will we lose?**

Answering these three questions will help us determine if it's appropriate to take on the fire drill, and if so, when it's appropriate for us to do so. Whenever a fire drill is presented to one of our team members, they should first try and answer these questions for themselves. If they cannot determine the answers for these questions, or if the request involves more than just them, it should be brought up to the team after [stand up](#stand-up). Team members should never feel pressured to take on a fire drill; if they do they should ask the team for support to relieve that pressure. Determining the answers to these questions should be quick, ideally taking no more than 15-30 minutes.

### Are We Responsible?

This is the most important question to ask. Not all tasks, whether they are asked by someone else or they are something we personally have identified, are our responsibility to work on. Even on things with which we have a lot of domain expertise or have previously worked, resolving whatever the issue at hand is may not be up to us. Our primary responsibility is to the project we're working on. If the task is not something directly related to the work we're doing, especially that we're doing this [sprint](#sprint), it's likely not our responsibility. If an issue _is not_ our responsibility, we may still want to take it on; if so, this should be done outside of our normal work, either on our personal time or during our [10% time](#10-time) each sprint.

### How Much Time Will It Take?

If we've decided that we are responsible for the task, or have decided that it's worthwhile doing anyway, our next question is to understand how long it will take. Our schedules have built-in time for small non-sprint related tasks, so a task may be small enough to slip in to that period. Other tasks may take longer to do; it's important that we do not underestimate the commitment we're looking to make. Fire drills tend to be more complex than they appear at first glance; whatever estimate is made for the amount of time it will take should be tripled to guess at a worst-case scenario for duration. The actual task will likely take somewhere in the middle.

### What Will We Lose?

If we are considering taking on a fire drill, and we're considering doing it during our sprint time (as opposed to personal or 10% time), we need to consider what from our forecasted sprint we are not going to be able to complete. Our board and [capacity](#capacity) are meant not only to help guide our work, but to protect us from fire drills and "can you just"s. If a fire drill is something related to our product, but it's not high enough priority for us to stop or lose momentum on our current work, it should be added to New Issues and groom in to our backlog. If we estimate that a task will take more than an hour to do, the complexity of that task is likely large enough that we're going to lose work.

The three above questions can be used to help us identify if a fire drill is something we should take on, whether as an individual or as a team. Remember, _it's OK to say NO_. It's also OK to have a personal backlog of tasks to get back to during personal or 10% time. We do want to avoid, however, taking on work that will impact our ability to deliver our project. Using this framework can provide us with a solid foundation for having the right discussion around these tasks.

## Team Ceremonies

| Monday | Tuesday | Wednesday | Thursday | Friday |
|:------:|:-------:|:---------:|:--------:|:------:|
|   -    |    -    |     SP    |    SU, DC    |  SU    |
| SU, BG |   SU    |     SU, RP    |    SU, DC    |  SU    |
|   SU   | SU, D, R|     -     |    -     |    -   |

- **SU** - _Stand Up_
- **BG** - _Backlog Grooming_
- **RP** - _Research Priming_
- **D** - _Demo_
- **R** - _Retrospective_
- **SP** - _Sprint Planning_
- **DC** - _Design Critique_


### Stand Up
Stand Up is a 10 minute block of time set aside from 10:00-10:10 Pacific. During Stand Up, the each member of the team goes around and in-turn discusses what they worked on the previous day, what they are working on today, and anything that may be blocking their progress (collectively, an update). Cross-talk, questions, or further inquiries should be held until after every team member has given their update.

### Backlog Grooming

Backlog Grooming is a 3 hour block of time set aside from 13:00-16:00 Pacific. During Backlog Grooming, the team goes through our New Issues, determines if stories are ready to be [sized](#size) and moved in to the Backlog (or moved to the Icebox), and issues in the backlog are prioritized. This time is also set aside to write new issues, if needed.

### Research Priming

Research Priming is a 30 min block of time set aside from 10:15-10:45 Pacific. During Research Priming, the researchers & Product Owner (and any other team members who would like to join) go through all issues with the labels `exp: research` and `status: research opp`. This is when we will assess and consolidate existing research opportunities so they're in team story fidelity, ready for backlog grooming with the team. If appropriate, we can generate new research opp issues during this time as well.

### Demo

Demo is a 1 hour meeting that happens 15:00-16:00 Pacific at the end of each [sprint](#sprint). During Demo, the team goes over the issues they've completed the previous sprint, walking the everyone through their work. This provides all team members the ability to see everyone's work from the previous sprint. Demos will be broadcast and can be attended remotely via (video meeting link).

### Retrospective

Retrospective is a 1 hour meeting that happens 16:00-17:00 Pacific at the end of each [sprint](#sprint). During Retrospective, we discuss how the previous sprint went; things we would like to continue doing, things that did not go as expected, things about our process we'd like to improve upon moving forward. These are [blameless meetings](https://codeascraft.com/2012/05/22/blameless-postmortems/), designed to be open and honest without fear of repercussion, to allow the team and the project to grow in a healthy and sustainable manner.

### Sprint Planning

Sprint Planning is a 1 hour meeting that happens 10:00-11:00 Pacific at the beginning of each [sprint](#sprint). During Sprint Planning, the team goes through the [Backlog](#backlog), assigning issues to one or more individuals to complete, adding those issues to a sprint, and moving those issues into To-do pipeline.

### Design Critique

Design critiques is a 1 hour meeting that happens 10:15-11:15 Pacific every week on Thursday directly after stand-up. Attendance is highly encouraged for all designers on the team. During the design critique feedback will be provided on any designs that are being shared. It is not expected for all designers to have work to share at this meeting because we are encouraging informal design critique whenever it is needed before the formal design critique. 


## Terminology

The following terminology is borrowed from various Agile practices.

### Pipeline

A `pipeline` is a representation of a step in the process towards completion. Pipelines are usually visualized as columns, with each pipeline arranged in order according to their position in the overall process. When arranged together they form a `board`.

### Size

An issue's [`size`](#sizing) represents its relative _difficulty_ and _risk_, as compared to all of the other issues we have in our project. Difficulty is the amount of effort it will take to complete an issue. Risk is how likely this issue can be completed in a [sprint](#sprint). Risk can encompass such concepts as if all prerequisites can be met, if all required research can be completed, if the difficulty may change given unknowns before starting work, etc… Size is measured in _story points_, a unitless number. Size is _not_ a measurement of hours of work required to complete an issue.

### Sprint

A `sprint` is a 2 week period of time in which the team [forecasts](#capacity) what issues they are likely to complete. Constraining the working window to a short period of time allows the team to change direction quickly, as needed, ensure progress is made and iterated on rapidly and provides a human-realistic period of time to plan into the future. Planning longer than 2-3 sprints into the future with meaningful fidelity becomes difficult with fast moving projects, so sprints allow teams to keep themselves honest with what they're able to deliver. Our sprints start on Thursdays and end on Wednesdays.

Sprints are tracked via Github milesontes and include their sprint number and a short description of the work being completed, as well as an optional long description describing the working being accomplished in more detail.

### Capacity

Every individual participating in a [sprint](#sprint) has a maximum number of story points they are able to confidently accomplish in that given amount of time. When an individual is assigned an issue, they are `committing` to completing that in the given sprint, and the issue's [size](#size) is subtracted from their overall capacity. Capacity varies by individual, based on how much of a given sprint they can devote to completion of issues on their own. Individuals who spend a lot of time reviewing the work of others, like leads, or if someone is out for a period of time during a sprint, may have their capacity lowered. A baseline capacity of 21 should be used, and adjusted up or down as needed per individual per sprint.

### Epic

An `epic` track multiple issues together towards a desired outcome, independent of [sprint](#sprint). Epics should be labeled with the epic label.

### 10% Time
Our team believes in personal growth. In order to support this, we have agreed to dedicate one full day per sprint to personal growth outside of our normal work. This amounts to approximately 10% of our time for a sprint, hence 10% Time.

## Sizing

Stories are sized with story points which are a unitless measure of difficulty and risk based on the Fibonacci sequence.

Difficulty is the amount of effort it will take to complete an issue, but not necessarily number of hours of work something may take. Something can be easy, just take a lot of time to do (going through all of Greenkeeper and merging PRs, for instance). Something can be difficult but take a short amount of time (dead-lifting a tonne).

Risk is how likely it is that something that can be completed this sprint. So “I know this Node module exists and does what I need” is low risk. “I don’t know if this exists, and if it doesn’t, or doesn’t do what I need, that’s going to add a lot of effort to this story” is high risk. Risk also encapsulates research that may need to be done to get something accomplished

**Size Descriptions and Examples**

| Size | Description | Examples |
|:------:|--------:|:----------|
| 1    | Mindless work | Small copy updates  e.g. [updating labels](https://github.ibm.com/improving/teams/issues/229), [adding to wiki](https://github.ibm.com/improving/teams/issues/119) |
| 2    | Mindless work with a hint of difficulty or risk | A bunch of copy updates, a few updates to markup |
| 3    | A smidgen of difficulty or risk | Small, well-defined enhancement to existing feature, with a few additional tests needed |
| 5    | A little difficult or risky | Adding new functionality within a reliable system |
| 8    | A little (more) difficulty and/or a little (more) risky | Developing a database schema, automating a new system |
| 13   | Difficult or risky (or a combo) | Integration with a new critical system for the first time |
| 21   | Very difficult or risky (or a combo) | Working with a well-known terrible third-party or investigating and implementing some new form of authentication |
| 22+  | This is an [Epic](#epic) |