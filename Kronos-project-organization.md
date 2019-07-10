# Project configurations

This project is organized as a [BDFL](https://en.wikipedia.org/wiki/Benevolent_dictator_for_life) with lieutenants and individual contributers. The BDFL (Justin Lewis) has god privileges with most, or all, privileges shared with lieutenants (project stewards). 

The BDFL provides overall project leadership and acts as a tie-breaker in team decisions. Lieutenants manage day to day project operations, can approve Pull Requests, and can push to the `master` branch. Individual contributers submit code contributions in the form of Pull Requests on feature branches.

The project uses two GitHub teams that provide different levels of access: `Owners` are the BDFL and lieutenants and have repo admin rights. `project-kronos` contains individual contributers and can create branches to contribute code.

The `master` branch is a protected branch, the "golden image", and only Owners may commit to it.


## The project kanban board

All work is defined by the team, documented as a GitHub issue, and worked through the [project-kronos kanban board](https://github.com/RoaringForkTech/project-kronos/projects/1).

Stories are generally written in the actor-action-achievement form to identify work to do, who it benefits, and how it moves the project forward. For example:

```
As an event consumer, I need a list of calendar urls that list local events so I can fetch those calendars, parse them, and add those events to our datastore.
```

The story should provide enough detail that an IC clearly understands the work required to complete the card and `done criteria` - how to know when the story is complete.

Stories may have labels like `bug` or `good first issue` to clarify issue and help prioritize the work.

After a story is created, it is groomed and prioritized by project owners. Owners will visit the project kanban board, click the `Add cards` button to list issues, and then place them in prioritized order in the `To Do` column.


## Working an issue

Individual contributers use the project kanban board to manage their contributions.

To view the project board, browse to [project-kronos](https://github.com/RoaringForkTech/project-kronos), click the `Projects` tab, then click `Project Kronos`.

The basic flow is:

* Select a card
* Create a feature branch - an isolated area to work the card
* Create a pull request - allow project reviews to review your contribution
* Commit the code to `master`

### Select a card

Review cards in the `To Do` column to find one that matches your skill level and available time. If you want to try a card that feels a bit ambitious, ask for a `code pair` in the `#project-kronos` slack channel. The code pair will collaborate with you on the card. It's a pretty enjoyable way to work and you will likely learn more through that collaboration.

Once your card is identified, click on the card title link to show the card management dialog (a UI slide-in window on right of page). Click the `Assignees` gear icon and add yourself and your pair. Then move the card to the `In progress` column.

### Create a feature branch

All work is done in feature branches which provides an isolated area for your work, and a unit of work to contribute to the main project branch.

To create a new feature branch:

1. In PyCharm, with the `project-kronos` project open:
1. Pull the latest version of `master`.
    * Right-click the `project-kronos` folder in the Project tab of the left sidebar
    * Select Git -> Repository -> Pull...
    * Click the Pull button
2. Create the feature branch
    * In the bottom right of the window, click `Git: master`
    * Click `New Branch`
    * Enter a new branch name; a short descriptive name, or `issue-NNN`
    * Click OK
    * The new branch will be created, checked, and the dropdown list will read `Git: issue-NNN`

Implement the card.

### Create a pull request

After work is complete, you commit that code to git, push your changes to GitHub, and create a pull request.

To commit your work:

1. Right-click the `project-kronos` folder in the Project tab of the left sidebar
1. Select Git -> Commit directory...
1. Review all changed files, make final changes, exclude files if necessary
1. Create a commit message. The first line is a 50 character description of the work. Skip two lines and provide additional comments as necesary. No line should be more than 60 characters long.
1. Select Commit -> Commit and Push...

Your code is now available under your branch in the public repo.

To create a pull request:

1. Browse to [project-kronos on GitHub](https://github.com/RoaringForkTech/project-kronos)
1. There should be a yellow banner at the top of page with a `Compare & pull request` button on the right - click that button
1. Comments from your git commit message above should be automatically entered, adjust them as necessary.
1. Click the Reviewers link to add a reviewer - `RoaringForkTech/owners`
1. Click the Create pull request button.
1. Browse to the project board, move your card to the Pull request column.


### Commit code to master

When project owners are notified of a new PR

1. One of the owners will assign the PR to themselves and make comments about changes needed.
1. When all issues are resolved, the PR is merged into master.


After the PR is merged, Individual contributors will:

1. Switch to the master branch
1. Delete their local copy of their feature branch
1. Pull latest from master




