# Definition of Done

If IMPROVER code change:
 1) Meets acceptance criteria in issue (if it is a bugfix PR, the bugfix PR should accurately spell out the problem being fixed with a user story).
 2) Meets [code style guide](https://github.com/metoppv/improver/wiki/Code-Style-Guide).
 3) All new plugin functionality unit tested if it is reasonable to do so (i.e. if the code is anything other than obvious).
 4) CLI acceptance tests have been added if CLI has been added. The known good output (KGO) for these tests should be added and committed to the version controlled acceptance test repository (if accessible).
 5) All tests pass (should be run locally using /bin/improver-tests as well as checking travis passes).
 6) Codacy GitHub check passes (if Codacy raises something unreasonable, ask for a tweak to be made to Codacy settings to allow it to pass)
 6) Known bugs fixed, or follow-on issues have been raised. Make sure the product owner is aware of any follow on tickets that have been raised.
 7) Reviewed by at least one person, but always at least 2 for serious non-bugfix changes.
 8) Ensure licence information referred to in the [code style guide](https://github.com/metoppv/improver/wiki/Code-Style-Guide) is included within any new files.
 9) Prepare input to sprint demo e.g. slides.

If IMPROVER suite change (not in this repository):
 1) Meets acceptance criteria in issue (if it is a bugfix PR, the bugfix PR should accurately spell out the problem being fixed with a user story).
 2) Follows basic style guidelines (indentation, naming, etc) in Section 2 of https://cylc.github.io/cylc/doc/suite-design-guide.pdf
 3) Known bugs fixed, or follow-on issues have been raised. Make sure the product owner is aware of any follow on tickets that have been raised.
 4) Record any scripts that have been created to patch problems with plugins when writing a suite. A ticket for this is available - IMPRO-304
 5) Update documentation. Once we have full documentation, update this, in the meantime update IMPROVER suites page on confluence.
 6) Reviewed by at least one person, at least 2 for large changes
 7) Prepare basic input to sprint demo e.g. slides