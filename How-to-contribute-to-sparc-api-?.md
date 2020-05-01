### Where do I see the issues being worked on?
SPARC api uses Wrike for the project management. In order to contribute, a developer should reach out to the SPARC team by clicking on "Contact us" at https://sparc.science/

### What kind of git workflow(s) do we expect developers to follow?
[Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)

### Who will review Pull Requests (PR)?
PRs are reviewed by peers. At least one reviewer approval is necessary for a PR to be merged.

### What are the criteria for a PR to be accepted?
- Pass CI, which is setup to run the tests via `pytest`
- Approved by one or more contributors
Questions that each PR should be able to answer include but are not limited to:
- Does this code meet the existing project's coding style and/or standards?
- Does the project have the necessary unit and/or integration tests written?
- Is there documentation capturing how to regression test this feature?
- Does this code impact any existing modules and/or tests?
- Are performance benchmarks required?
- How will data flows be validated?
- Does this require any updates to existing architecture designs?

### What are the requirements for tests?
The tests should at a minimum ensure that the acceptance criteria are met and demonstrate it clearly.

### Is there any code style guide?
coming soon

### How do we check coverage of tests?
- [Heroku](https://dashboard.heroku.com/pipelines/a96bf9c8-d231-4eaa-9524-b3a04bd3d6bc/tests/35)

### How is staging managed?
Code is automatically deployed to staging when merged to `master` on Heroku. Staging also shows draft content in Contentful.

### How should a developer test their code prior to submitting a PR?
TBD

### Should a PR be created at the start of a tranche of work or the end?
- A feature branch is typically created at the beginning of the work, and a PR is created at the end when ready to be reviewed and merged.

### How should github issues be used vs Wrike tickets (especially given the closed Wrike tickets vs the openness of the code itself)
We currently do not use github ticket system. If feedback is provided through github, we will create a ticket in wrike and maintain open communication on the github ticket. 