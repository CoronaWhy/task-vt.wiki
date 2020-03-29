This page covers how to land a pull request (PR) and other aspects of writing code for task-vt other than the actual writing of the code. For guidance on designing APIs, documenting, and formatting your code, see the Style guide for repo document.

## Overview
The general process for submitting code to a task-vt repository is as follows:

1. Get matched to a task by one of the V&T team leads (@dnsosa). These tasks will come from the CoronaWhy V&T Trello board (link). Ask @dnsosa for access if you aren't on it yet. These Trello tasks will correspond to Github issues as well. Let @dnsosa know if you're having trouble finding the relevant issue.

2. Branch the repository on GitHub

3. If the work you are doing requires making some design decision, please solicit feedback from the V&T Task Force as you see necessary, and PLEASE document this as comprehensively (without being overly verbose!) in your docstrings and notebooks as applicable.

4. Hack away! **Please make sure all code is tested**. We want to make sure everyone's code works well together and nothing breaks.

I repeat, **everything must be tested to get a PR**. Please contact @dnsosa if you think your case warrants an exception to the testing rule.

Please follow the Style guide in the code you write (LINK HERE). This style guide gives best coding practices and enforces PEP-8 standards.

5. Submit this branch as a PR to the relevant task-vt repository. 

6. Get your code reviewed by one of the reviewers.

7. Make sure your PR passes all pre-commit tests. Wait to get the green-light from a coding reviewer admin before merging your changes.

8. Watch post-commit tests on the dashboard to make sure everything passes. If anything goes wrong, revert your patch and study the problem.

### Using git
Assuming your environment has been properly configured according to these instructions [LINK?], follow these steps to get started working on a patch [???]:

- `git fetch upstream`
- `git checkout upstream/master -b name_of_your_branch`
- Hack away!
- `git commit -a -m "<your informative commit message>"`
- `git push origin name_of_your_branch`

GitHub provides you with a link for submitting the pull request in the message output by git push.

[INCLUDE NOTE ABOUT NOTEBOOKS]

Please make sure all your patches have detailed commit messages explaining what the problem was and what the solution is.

You must complete the Contributor License Agreement. You can do this online, and it only takes a minute. If you've never submitted code before, you must add your (or your organization's) name and contact info to the AUTHORS file. [NECESSARY?]
