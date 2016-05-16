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

Once you add an issue into Github. It will automatically populate the **Backlog** column on our [Waffle board](https://waffle.io/psu-libraries/library_data_services_model). 

