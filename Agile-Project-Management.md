The proposed agile project management is a hybrid of agile techniques (Scrum, Kanban, etc.) and what seems to be working for our team.

We will split project management into three axes: Roles, Board & Stages and Process.

## Roles

In our process there are four main roles:

- **Product Owner (PO)**: The PO is responsible for communicating with the product's stakeholders and eliciting their requirements in the form of features. He is also responsible for showing working versions of the product in the end of every sprint to the stakeholders and requesting their feedback. From the interaction with the stakeholders the PO inserts and prioritizes items into the board for future development in the next development sprints. He is mainly responsible for depicting the business value of the product to the board.

- **Head Developer (HD)**: The HD (a role similar to the Scrum Master, but since we are not exactly Scrum we've renamed it), is responsible for helping the PO setting up the Board. She also helps assigning items to developers and helping remove technological roadblocks that inhibit the team from making progress. She is mainly responsible for depicting the technological aspects of the product to the board in an effort to maximise its value. The HD can also be a Developer.

- **Developer (D)**: The Developers (the role can be assigned to more than one person) are responsible for delivering the items they are assigned during the sprint planning progress. In collaboration with the PO and the HD in the beginning of the sprint, they decided which features will be implemented in the current sprint.

- **Manager (M)**: The M is the business responsible for the success or failure of the product. She does not follow the process of product development as a team member, but she wants to have insights on the progress of the team and the quality of the delivered product.

## Cards, Boards and Columns

The board is divided into 8 columns. This is [an example board](https://github.com/cyclopt/js-starter-kit/projects/2) built using GitHub Projects functionality. The actual project board of this wiki is found here:  [Wiki Board](https://github.com/cyclopt/js-starter-kit/projects/1). Alternatively the team can also use Trello or a similar product.

### Cards

Each card can be of three different types. The type of the card is defined using labels. Each cards can be:
- A **feature**: A complete story that if implemented it will give value to the user.
- A **bug**: Something that does not work correctly from the things the PO has agreed to do with the stakeholders. If it is an enhancement, i.e. something that adds value but was not decided in a previous feature, then it is a feature not a bug! Bugs open for features that they are accepted (i.e. they have passed the developer testing and the Quality Assurance process) and not for features that are currently in progress.
- A **chore**: Something the team must do, but is not directly visible to the user. For example: design the schema of the database, set-up the continuous integration system, upgrade the dependencies, technical debt issues, refactoring etc.

For feature cards it is necessary to have a checklist of acceptance criteria, a descriptive title of the feature, if possible in the form: _"the user should be able to ..."_, a detailed description of what needs to be done for this feature and mockups if possible.

Also a card can be a note which can be used either for the purpose of keeping notes or for cards that are not yet detailed enough to become features.

For the cards on can use [the writing syntax of GitHub](https://help.github.com/categories/writing-on-github/).

Also cards can be assigned points. Usually cards have two points. Points estimated and points burned. Points estimated is a measure of the difficulty of the task, while points burned can help in the burn out chart or see how many points are remaining to be burned in a sprint.

To track points of cards in GitHub you can use the [github-project-story-points](https://github.com/kyrcha/github-project-story-points) Chrome plugin.

### Incubator

The Incubator usually holds incomplete feature in the form of notes, which the PO needs to convert into Issues/Features and move them to the Backlog column.

After the Incubator and till the Deployed list everything should be also GitHub issues.

### Backlog

The product backlog lists all features, enhancements, bugs, fixes and chores that constitute the changes to be made to the product in future releases. From here the team takes cards and moves them to the Sprint planning list. If using automation new or re-opened issues should be appear in the Backlog. [Example Issue](https://github.com/cyclopt/js-starter-kit/issues/8)

### Sprint planning

The list contains whatever needs to be completed by the end of the sprint. After the sprint planning, every issue should have an assigned team member, estimated points, clear acceptance criteria (on which the tests will be based), a priority (cards in the top of the list are of higher priority). [Example Issue](https://github.com/cyclopt/js-starter-kit/issues/7)

### In progress

Features (bugs, chores) actively being worked on should be in this list. The Developer one by one checks the acceptance criteria found on the issue as they are being implemented when the tests for those have passed. [Example Issue](https://github.com/cyclopt/js-starter-kit/issues/9)

### Delivered

When the feature has satisfied all the acceptance criteria and it is thoroughly tested (preferably in an automated way), the feature is closed and through automation is moved to the Delivered list. Through Continuous Integration and Continuous Delivery processes the delivered features are deployed to the staging server. From this list the PO (or a Quality Assurance responsible if available) can take features and bugs from the list and move them to Quality Assurance. [Example Issue](https://github.com/cyclopt/js-starter-kit/issues/10)

### Quality Assurance (QA)

The cards in the QA list are checked by the PO if they really do what they are supposed to be done. If they do they are moved to the Accepted list. If not they are re-opened and automatically moved to the Backlog list. The PO should also edit whatever he things will lead to the acceptance of the cards the next time. [Example Issue](https://github.com/cyclopt/js-starter-kit/issues/11)

### Accepted

This list contains the features and bugs that have passed quality assurance and the chores.

### Sticky

The list contains cards (notes and issues) that we need to have easy access to them the time,  like these guidelines 😃.

## Process

The first thing needs to be done is to declare the sprint iteration: weekly, bi-weekly, tri-weekly or monthly.

At the beginning of every sprint the team has a meeting and they decided what can go from the backlog to the Sprint planning list based on the priorities set up by the PO. Also every feature is assigned to a Developer. Even if more than one developers can work on a feature, one is responsible.

The Sprint starts and the developers must deliver working and tested software that fulfils all acceptance criteria set up by the PO.

Through the CI/CD process every commit gets build, tested and deployed to the staging server.

The PO (or the QA) then takes cards from the Delivered list and makes a quality assessment test. If the test passes the card is moved to the Accepted list else the card is re-opened and is moved to the Backlog. Accepted features are built, tested and deployed to the production server again through automation.

While the Developers implement the features and correct the bugs, the PO prioritises the backlog, elicits new features and writes detailed descriptions and acceptance criteria for the issues.
