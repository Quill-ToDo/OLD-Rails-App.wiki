# Manifesto
> Team members: James Daus, Lily Davisson, Raluca Ghilea, Colin Jones, Devon Lee, Alex Wu

We would like to create a to-do list app which is fun to use and combines the most helpful features of already existing software, such as separate start and end dates for tasks and quick-add through natural language processing.

## Core features:
* a synchronized list and calendar view for tasks (need to workshop + refine visuals and functionality)
* the ability to add any number of different assigned “work” dates/subtasks for a task as well as a final due date
* very fast creation of tasks using natural language processing
* one-click addition of subtasks
* drag to reschedule tasks
* a system to encourage the user to redistribute work more evenly if they have too much work assigned for one or more dates.

## Nice features if we have time:
* different projects/categories for tasks
* different priorities for each task
* side-by-side list and calendar view
* different list views: daily, more days, week, infinite scroll through days 
* different calendar views: month, week, day… more?
* optional reminder/alerts for tasks
* adding descriptions/more detail to each task in an individual task view
* calendar synchronization with other calendar apps so that you can see how many events you have for each day
* modding system so users can create reward systems for completing tasks
* it would be nice if we could make the appearance customizable as well

## Detailed Description
### List and Calendar View
Our app will support a vertical list pane of tasks arranged by date. We should eventually support a daily view, multiple day view, week view, infinite scroll by date view. We will also aim to support a calendar+gantt-chart view of the same tasks.
These may start as separate pages/views, but should eventually add support for viewing both side-by-side. You should be able to toggle between a calendar view and a list view. 

### Separate “Work” and Due Dates and Quick-Add with NLP
Notion supports assignment of separate “work” and “due” dates for tasks, but the process of adding a task takes too much time as there are often many fields that need to be manually assigned through keyboard shortcuts or clicking drop-downs for each task (for example, a class that the task is in, its priority, the different work and end dates). Also, if one task has a field for a work date, every other task in the database will have the same field, even if nothing is assigned to it. That means in a situation where one task should have five different dates assigned to work on it, those empty fields will show up in a task which only has a due date assigned. There is also no native support for subtasks. Other apps which support subtasks and separate work and end dates like ClickUp have the same problems. It’s workable, but a better solution is definitely possible. Todoist has a wonderful quick-add feature where you type a phrase like “do my SWE reading every Tuesday at 5 pm #SWE” and a recurring task will be added at the correct time under the SWE project. However, they do not support a calendar view or separate work and due dates. 
    We would like to implement a solution which supports NLP addition of tasks to shorten the time needed to create a task with many subtasks/different work and end dates. An example process could look like the following: 
* The user types “Start SWE project this Tuesday and complete by next Tuesday”
* The task is translated and added
   * On the list view: A task is added with a round checkbox by this Tuesday with the title “Start SWE project”. A line spans from this date vertically down past every other date until next Tuesday where there is a square check box. The title next to this box reads “Complete SWE project”.
   * On the calendar view: A line of the same color on the list view is added to the calendar view with the same round start check box and square end box, spanning from this Tuesday to next, horizontally. 
* The user renames the title of the due date task to be “Turn in”
* The user decides they want to work on this project on Wednesday, so they click on that line where it passes the Wednesday section in the list or calendar view. A round checkbox appears. 
* They decide to add the title “Implement ideas” to this new subtask. 
* As they progress through the week, each day they see a daily to-do list of the tasks they need to complete. On Tuesday, they see “Start SWE project”. On Wednesday, they see “Implement ideas”

If we have time to add to the algorithm, it would be great to support the addition of subtasks through NLP.


### Encouraging Work Redistribution
We will have a system in place to detect whether a user has “too many” (threshold defined by the user) things to work on in any one day. This could be accomplished through changing the color of that day to a more alarming hue as more tasks are assigned, or just showing counters by each day of the number of tasks that are due and need to be worked on. For a color-blind accessibility feature, we could also include varied shapes in addition to color.
If the user wants to redistribute their work, they can drag a checkbox from one day to the next. Continuing the previous example, if the user decides they want to implement the coding solution on Friday, they would simply drag the round checkbox on the list or calendar view from Wednesday to Friday. We are discussing the inclusion of an auditory or visual reward for starting things early (relative to their due date) and redistributing work more evenly, such as the confetti easter-egg feature in Trello.

### Reward Systems
Everything should be pleasing to look at and fun to use. This could be through quick graphics (configurable and optional) like fireworks, or satisfying feedback sounds like a chirp on task completion or work redistribution. 
We also have ambitions of adding modding support (perhaps we could make it open source and leave it to the community?) so that users can add their own reward systems. For example, perhaps completing a task plants a tree in a forest or feeds a little animal companion.  
Rough Mockup/Visual



