# **As a Developer:**
* Implement the functionality required in the issue, and push the branch up to origin.
* Check the code with respect to the standards in the Definition of Done.
* Create a pull request.
  A main reviewer must be assigned, but adding multiple reviewers to the pull request is encouraged to help share expertise. The Scrum Master may be able to help with assigning issues for review.
* The relevant issue should be referenced within the pull request.
* When the above criteria are met, the issue should be moved into the "First Review" column.
* Respond to the reviewers' comments and update the pull request accordingly. This will be an iterative process.
* Once the first reviewer is satisfied, move the ticket forward into the "Second Review" column. Ensure that someone is aware of their responsibility to provide a second review.
* Respond to the second reviewers' comments and update the pull request accordingly. This will be an iterative process.
* By the end of the second review, the technical and scientific changes, if required, made in the pull request should have been thoroughly reviewed. If required from a scientific perspective, ensure that a subject matter expert is satisfied with the changes.
* Prior to moving the issue into the "Done" column, notify the Product Owner that the issue has been completed, and discuss the functionality implemented.

# **As a Reviewer:**
* Issues should be assigned to a main reviewer. Adding multiple reviewers to the pull request is encouraged to help share expertise. The Scrum Master may be able to help with assigning pull requests for review.
* All reviewers are encouraged to add comments to the pull request.
* Main reviewers should:
  1. Read the code and post in-line comments for suggested alterations. 
  2. Ensure unit tests are run and pass.
  3. Ensure command line interface acceptance tests run and pass.
  4. The Acceptance Criteria defined within the associated issue has been met.
  5. The criteria within the Definition of Done has been satisfied. 
  6. Ensure their testing is documented on the issue.
* Main reviewers should post comments to the pull request to show that they have completed: i, ii, iii, iv, v, vi.
* Things to consider when reading through the code are:
  1. Naming conventions and coding style - Does the code follow the expected protocols for formatting, style and naming? Do the names chosen make sense?
  2. Design - How does the code fit in with overall IMPROVER design? Is the code in the right place? Could the new code have reused existing code?
  3. Readability and Maintainability - Are the names used meaningful? Are the functions understandable, with the use of the provided docstrings and comments? 
  4. Functionality - Does the code do what is supposed to? Are errors handled appropriately? Have edge cases been considered?
  5. Test coverage - Do the tests provided cover the expected situations? Are the tests understandable?
* If this is a first review, the developer should then move the issue into "Second Review" and a second reviewer should ensure that the criteria listed above have been met. The Scrum Master can be consulted, if necessary.
* If this is a second review, the developer should contact the Product Owner prior to moving the issue into the "Done" column. The Scrum Master can be consulted, if necessary.
