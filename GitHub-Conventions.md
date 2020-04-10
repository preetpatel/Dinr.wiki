# Issues
#### There are 3 types of issues:
* **Feature requests** - To request a feature be added to the project
* **Bug reports** - To report a bug 
* **Documentation** - To request more documentation be added to the project

#### The issue life cycle looks like this:
1. Create the issue using one of the three templates. Labels will be automatically added, but you may need to add more labels and configure them if they're more specific.
2. Wait for the issue to be peer reviewed and approved. The label "needs-review" will be removed if it is ready to work on and the "approved" label will be added.
3. Once approved, the issue is assigned to a developer to work on. The issue should be added to the Project "Main" in order to automatically keep track of its life cycle.
5. Work is done on the issue.
6. Once a pull request is opened (referencing the issue that was worked on via a keyword such as "closes #3") and merged, the issue is automatically closed and has been completed.
7. Celebrate!

#### What makes a good issue, and what should I look for while reviewing?
Because issues are created using a template, you typically don't need to do much! The issue author has the responsibility to fill out the information required for the issue to be accepted. However, you should ensure that the information is in enough detail (i.e. the acceptance criteria explains exactly what is expected if someone were to take on this issue). In the case of a bug, you should also check that it actually exists, and that the issue isn't duplicated

#### Important Notes
* Don't work on issues that aren't assigned to you.
* Check whether or not the issue has been approved to work on before self-assigning it! The review process is important to filter out false bugs, duplicates and unimportant features.
* Don't solve multiple issues at a time in a single pull request (theoretically, your pull request should only reference one issue).
* You can always tag people in the comments of an issue!

# Labels 
There are 12 different types of labels, and understanding them is important to know what type of work it is, who can work on it, and whether it is high priority.
1. feature - an issue that details a feature to be added to the project
2. bug - an issue that details a bug report
3. documentation - an issue that details a change to documentation OR to the repository setup
4. front end - a feature/bug that is to do with the front end
5. back end - a feature/bug that is to do with the back end
6. ci/cd - an issue that details a request for ci/cd changes
7. testing - an issue that details test automation tasks
8. needs review - an issue that has not yet been approved by **two** reviewers and requires review
9. approved - an issue that has been approved by two reviewers and is ready for work
10. blocked - an issue that is dependent on another and cannot be started until that other issue is resolved first
11. research - an issue that details investigation or research that must be done for the project
12. wont fix - an issue that is low priority and won't be worked on