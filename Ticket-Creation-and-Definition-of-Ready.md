## Creating new tickets

### User stories
When creating new tickets you should follow the template provided:

>As a X I want Y so that Z
>
>Related issues: #I, #J
>
>Optional extra information text goes here
>
>Acceptance criteria:
> * A
> * B
> * C
>
> Subtasks
> - [ ] subtask 1 with link to pull request (or subtask issue if we it does not involve code changes)
> - [ ] subtask 2 with link to pull request (or subtask issue if we it does not involve code changes)

You should fill in the first sentence, explaining the functionality required and who will use it. Make sure you link to any related work, especially prerequisites. You can add more detailed descriptions and fill in the acceptance criteria to describe what tasks need to be completed and what testing might be needed.

Make sure they use the `Category: User Story` label.

A good reference for understanding what a user story is is here: http://www.romanpichler.com/blog/10-tips-writing-good-user-stories/

### Subtasks
We will use subtasks (which may either show up as a pull request or an issue) to divide the work up and review it in stages. We can then see how far through completing a story by ticking them off.
Make sure they use the `Category: Subtask` label.

### Epics
We will also be using epics which are really just huge user stories that are too big for one sprint. We can split off smaller user stories from epics which are pulled into sprints.
Make sure they use the `Category: Epic` label.

### Technical issues:

Technical issues and underpinning technical functionality may not fit into user stories. They should be labelled as `Type: Technical Debt` if they are fixes to code already implemented or `Type: Technical Infrastructure` if they are implementing new underpinning technical functionality.

## Ticket naming conventions
A new issue/ticket should be created following the layout below as a guideline. This helps to make it easier to find related issues. 

`Theme: Title`

A valid theme may refer to the primary piece of functionality affected by the issue. The title is a meaningful description of the issue's content.
Valid examples include:
* `Neighbourhood processing: Configurable radius by lead time`
* `Ensemble Calibration: Addition of log-normal CRPS minimisation`
* `Blending: Introduce variable blending weights with lead time`
* `Ancillary Generation: Set-up high resolution topography`
* `Governance: Level 1 data requirements`
* `Sub-grid rain: Improve behaviour at domain edge`

## Labelling issues
A number of labels are available for helping the categorise the available issues. Existing labels are:
### Type
* Administrative: The issue involves general administrative tasks, such as, arranging meetings. 
* Bug: The functionality is not behaving as expected.
* Documentation: The addition and/or improvement of documentation, either within the code, or in terms of writing documents and reports.
* Enhancement: An enhancement to existing functionality.
* Feature: New functionality that does not yet exist in the project.
* Investigative: A more open-ended investigation, into a technical or scientific development, which may or may not lead to future work to implement the results of the investigation.
* Maintenance: Improvements to the design, structuring and/or behaviour of a function. Can be viewed as the removal of minor technical debt to improve the supportability and maintainability.
* Optimisation: An optimisation task mostly focussed on improving the timeliness of processing.
* Review: A review of the current status of a piece of functionality is required, ahead of starting more work.
* Technical Debt: Previous issues have resulted in the accumulation of technical debt. These issues do the groundwork to remove the technical debt.

### Inactive: 
* Duplicate: A duplicate issue exists, or is already in progress to deal with the features described in this issue.
Invalid: The basis of this issue is invalid, so it is not actually required.
* Won't fix: For technical, scientific, administrative or other reasons, it is not possible to fix the problem described in this issue, and alternative solutions may need to be investigated.
* On Hold: Work started on this issue, however, the priority of this issue decreased, and is now On Hold, potentially until a firmer requirement can be established.

### Problem:
* Blocked: Progress on the issue is blocked. This may require input from others to resolve this issue, or progress of this issue is blocked until other issues have been resolved.
* Discussion: This issue is in progress but a broader discussion is required to continue making progress, in order to better understand the requirements, or obtain input into potential solutions to the problem.
* Help Wanted: Assistance is required, potentially in terms of an informal code review, or a dialogue to help make decisions regarding e.g. structuring, style preferences, etc.

### Size:
Sizes are used to provide estimates regarding the "size" of a given task. The size of a task should only be added to an issue after agreement with other team members regarding the amount of effort that will be required to fulfil the acceptance criteria stated on the issue. Options for the size are: 1, 2, 3, 5, 8, 13, 20, 40, 100, or alternatively described as [Story Points](https://www.mountaingoatsoftware.com/blog/what-are-story-points).

### Priority:
Priority labels indicate the perceived priority of a given task, relative to other tasks.
* Critical
* High
* Medium
* Low

## Ready to discuss
Tickets are ready for discussion if as much information as possible has been added to the ticket by the person raising the issue. It should then be discussed with the person who will carry out the work, and any others who may be involved (e.g people who may end up reviewing the change) or anyone able to give useful advice and input. This should ensure that the acceptance criteria are clear and everyone understands what is involved. The splitting up of the ticket into reasonable sized chunks also needs to be considered at this stage, to aid reviewing and to ensure that the simplest and highest priority functionality is implemented first.

After discussion the ticket should:
* Not be out of date
* Be unique, not be captured by other tickets
* Have linked to related work
* Have clear acceptance criteria including tests to be carried out or written

## **Ready** column on the board
If the ticket has all the relevant information on it, then it can be placed in the "Ready" column, so that everyone knows it is ready for work. This column may only exist temporarily whilst we work through getting all the tickets updated with all the information required for them to be ready to start work.
