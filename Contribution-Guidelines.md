# Contribution Guidelines

- [Working on the project](https://github.com/BLNDLYBLV/DWOC2020-Node_Builder/wiki/contribution-guidelines#working-on-the-project)
- [Commit message guidelines](https://github.com/BLNDLYBLV/DWOC2020-Node_Builder/wiki/contribution-guidelines#commit-message-guidelines)
- [Issues and bugs](https://github.com/BLNDLYBLV/DWOC2020-Node_Builder/wiki/contribution-guidelines#issues-and-bugs)
- [Feature Requests](https://github.com/BLNDLYBLV/DWOC2020-Node_Builder/wiki/contribution-guidelines#feature-requests)

## Working on the project

- Fork and clone this repository
- Add the add this repository to upstream
- Create a branch for the feature you are implementing
- Start working
- Make proper commits, with appropriate messages
- After finishing with the feature, pull from upstream
- Give a pull request with the appropriate message, with all the features you have implemented

## Commit message guidelines
- Each commit message consists of a header, a body and a footer. The header has a special format that includes a type, a scope and a subject:
```bash
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
Any line of the commit message cannot be longer than 100 characters! This allows the message to be easier to read on GitHub as well as in various git tools
### Example commit message
```bash
feat(Profile): display QR code

fetch the QR code from API and display it on the Profile page (ProfileFragment.kt)

fixes #1234
```
- A good rule of thumb for the commit message is to have a present tense verb, followed by whatever it is you're doing in as much detail as possible in 50 chars. Capitalize words correctly and follow general English.

[Refer to this amazing article](http://karma-runner.github.io/0.13/dev/git-commit-msg.html)

## Issues and Bugs
If you find a bug in the source code or a mistake in the documentation, submit an issue to The GitHub Repository. Even better you can submit a Pull Request with a fix.

## Feature Requests
You can request a new feature by submitting an issue to our GitHub Repository