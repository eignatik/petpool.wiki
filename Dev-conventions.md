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

## Notes
1. Always use a reformat code functionality before you push some changes.
2. Please use English to express yourself in commit messages, code comments, PR, etc as we consider the possibility of English speaking persons participation. You probably won't be using English a lot of time. 