## Overall

## Prerequisite  

1. Java installed not older than 9th version. Better to update to 12th.
1. Community or Ultimate version of Intellij IDEA.
1. Installed and configured Maven 3+
1. Installed and configured git

Advice: allocate for IDEA at least 2 GB of RAM (using VM Options under Help / Edit custom VM options: `-Xmx2048m` `-Xms512m`) 

## Steps to configure project

Using console
1. navigate to the place you want to store the project
1. `git clone https://github.com/eignatik/petpool.git` (note: directory `petpool` will be created automatically)
1. proceed to step number 3 in "Using IDEA"

Using IDEA 
1. open IDEA
1. in the project viewer select "checkout from VCS" and select "import from GitHub" and put there a link `https://github.com/eignatik/petpool.git`
1. ...


## Helpful notes

If you encounter inability to start the project due to error with "heap size" kind of things, you need to adjust the memory allocated for Java process in run configuration in IDEA. (desc will be later) 