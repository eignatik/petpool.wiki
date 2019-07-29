## Conventions
### Code-style guidelines are Google guidelines based. 
If you don't have Google guideline installed in IDEA, here is the link to the [IDEA style xml](https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml) that should be used.
This configuration will help you to automatically adjust your code.

Steps to achieve:
1. download xml file mentioned above
1. in IDEA open Preferences > Editor > Code Style
1. press a little cog on the right side of "scheme" com-box
1. select "import scheme" and then "Intellij IDEA code style XML
1. Save it as new scheme

Advice: keep **Wrap on typing** option in the same section enabled

### Enable empty lines as the last line in new files

Ensure that you have enabled the option under this path: **Preferences / Editor / General - Ensure line feed at file end on Save**

Sometimes in *nix-like systems in some circumstances a lack of empty line could be treated as file hasn't ended which can cause errors and discrepancies. 

## Task tracking

For Stories the next template is used:

```
## Description

...

## DoD
1. ...
1. ...
...

## Implementation Notes

...
```

For Stories the next template is used:

```
## Description

...

## STR
1. ...
1. ...

## DoD
1. ...
1. ...
...

## Implementation Notes

...
```

Each task is assigned to team TM1, TM2, or TM3.

Task should also contain a link to the Epic task if there is any.

Using labels it's possible to describe estimation.

Using milestones we describe sprints.

## Code Quality 

We are writing tests. We prefer to use TDD. But you are not forced to use TDD. But you are forced to write tests on the code you invent. 

There is a Sonar job configured that collects all the code smells, mistakes, and uncovered lines you left. You always can check your technical debt in the [Sonar - back-end project](https://sonarcloud.io/dashboard?id=eignatik_petpool) and [Sonar - front-end project](https://sonarcloud.io/dashboard?id=eignatik_petpool-ui).

Please refer to the [video](https://youtu.be/5pb1wseEXog) to understand how to find your technical debt in the Sonar.

## Notes
1. Always use a reformat code functionality before you push some changes.
2. Please use English to express yourself in commit messages, code comments, and documentation.
3. **It's okay to use Russian language in PRs, comments on GitHub, in task tracking.**