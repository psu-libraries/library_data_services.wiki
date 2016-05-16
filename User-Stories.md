We'll be entering our user stories as issues on Github, then using a Waffle.io board that integrates with Github to organize them further. By using labeling conventions, milestones and markdown, it is possible to create a very organized and actionable project plan that without too much work. We can work from a common template and a set of milestones and labels.

## User Story Issue Template
> I will have a copy of this in the repo too.

> *NOTE: * comments in code snippets (the part below under description) have pound signs (#). Thats just for extra explanation. You don't typically add those in an issue.

**Title: ** User Story Template

**Description: **
```markdown
  
  # The user can be linked to the persona with a full URL.

  As [Random Citizen](https://github.com/psu-libraries/personas/wiki/Random-Citizen) I would like to **do something** something that has **some value**.

  ### Prerequisites
  # Don't start this issue until the these are done 
  # There is a checkbox button on the WYSIWYG menu on issues. Or you can just type in the characters 
  # The syntax #6 is NOT a comment. The pound sign number links to issues (a bit confusing I know)

  - [ ] #6 Links to Dummy Issue 1 as prerequisite  

  - [ ] #7 Links to Dummy Issue 2 as prerequisite

  ### Criteria
  > These are particular to this user story.

  - [ ] Does thing 1 

  - [ ] Does thing 2 

  ___
  > These are included in all user stories.

  - [ ] Documentation

  - [ ] Passed User tests
```

You should also add appropriate labels and a milestone. Don't worry about getting it right. These things can always be changed and often are as the group works on a story.


## Working with User Stories in Waffle.io

The Waffle board is divided into several columns. Waffle has four by default and I added two. The four default columns are **Backlog**, **Ready**, **In Progress** and **Done**. I added **Icebox** and **Needs Review** as they are often used. 

### The Backlog
Once you add an issue into Github. It will automatically populate the **Backlog** column on our [Waffle board](https://waffle.io/psu-libraries/library_data_services_model). This can be thought of as a repository of ideas. Typically a team will work on these until they are deemed ready for development. The criteria for this varies, but generally backlog items are ready when they represent a chunk of work that can be done in a week or two, but this varies between projects and groups.

### The Icebox
User stories that really can't be developed can go here rather than just closing them. This keeps them in mind just in case the situation changes. This might be new developments that make it more promising, extra funds etc.

### Ready
Once a Backlog item has been *groomed* and is deemed ready to work on its added to the **Ready** column. Waffle automatically adds a *Ready* label. They are prioritized as well. Waffle lets you assign *points* if you want. These represent how difficult or time consuming the task is. There is also a concept of *value* that isn't represented. The product owner and/or team tries to prioritize items to maximize the value to cost ratio.

### In Progress
Items are pulled from the Ready column (sometimes other columns) to be worked on. At this point it should be assigned an owner, although there can be a team working on it. Usually, an assignee is limited to a certain number of items. Once the limit is reached, no more items are allowed until some are finished. The team is usually identified by adding comments, and become participants in the Github issue. Again, Waffle.io automatically removes the *ready* tag and gives it an *in progress* tag.

> *NOTE:* The column labels are there even if you don't see them in Waffle.io.  You will see them on GitHub.

Items in the checklist are checked off.

### Needs Review
Once all the checklist items are checked and the assignee is satisfied, it gets moved to the **Needs Review** column. The product owner or the group, verifies that everything was done and closes the issue. 

### Done
The issue is done. Waffle.io will archive the issue after a certain amount of time.

Doing the process this way ensures that items actually get done. It avoids two common problems. Items lingering in a to do list and Items being considered done when they aren't.

