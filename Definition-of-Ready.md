## Creating new tickets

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

You should fill in the first sentence, explaining the functionality required and who will use it. Make sure you link to any related work, especially prerequisites. You can add more detailed descriptions and fill in the acceptance criteria to describe what tasks need to be completed and what testing might be needed.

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
A number of labels are available for helping the categorise the available issues. Existing labels for the "type" of an issue are:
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

## Ready to discuss
Tickets are ready for discussion if as much information as possible has been added to the ticket by the person raising the issue. It should then be discussed with the person who will carry out the work, and any others who may be involved (e.g people who may end up reviewing the change) or anyone able to give useful advice and input. This should ensure that the acceptance criteria are clear and everyone understands what is involved. The splitting up of the ticket into reasonable sized chunks also needs to be considered at this stage, to aid reviewing and to ensure that the simplest and highest priority functionality is implemented first.

After discussion the ticket should:
* Not be out of date
* Be unique, not be captured by other tickets
* Have linked to related work
* Have clear acceptance criteria including tests to be carried out or written

## **Ready** column on the board
If the ticket has all the relevant information on it, then it can be placed in the "Ready" column, so that everyone knows it is ready for work. This column may only exist temporarily whilst we work through getting all the tickets updated with all the information required for them to be ready to start work.
