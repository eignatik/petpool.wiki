## Overall

## Prerequisite  

1. Java installed not older than 11th version.
1. Community or Ultimate version of Intellij IDEA.
1. Installed and configured git

Advice: allocate for IDEA at least 2 GB of RAM (using VM Options under Help / Edit custom VM options: `-Xmx2048m` `-Xms512m` - IDEA restart might be required)  

## Steps to configure project

### Downloading the project 

Using console
1. navigate to the place you want to store the project
1. `git clone https://github.com/eignatik/petpool.git` (note: directory `petpool` will be created automatically)
1. proceed to "configure the project"

Using IDEA 
1. open IDEA
1. in the project viewer select "checkout from VCS" and select "import from GitHub" and put there a link `https://github.com/eignatik/petpool.git`

### Configure the project

Probably after importing the project you will see a Gradle pop-up in the right bottom corner of the screen.
You can choose "Enable auto import" or "Import changes". In case of the second option you will need to make import manually again when new dependencies added.
 
![](https://docs.geotools.org/latest/userguide/_images/auto_import.png) 

### Run

Try to run Application class. If it started you are lucky one!

**What if it didn't?** 

![](https://eignatik.space/wp-content/uploads/2019/07/Screenshot-2019-07-12-at-21.15.51.png)

Analyse the error log. Probably you have wrong version of Java. Try to configure IDEA to use latest Java version (not earlier than 11th version).

 Contact us if you experience issues.


## Helpful notes

### Lombok doesn't work

You may encounter the issue that Lombok annotations don't work in your project at all. It's know issue, don't panic. All you need to do is to turn on Lombok annotation processor in IDEA preferences. 

Go to IDEA preferences / Build execution.. / Compiler / Annotation Processor

Enable the option "enable annotation processing" as below:

![](https://eignatik.space/wp-content/uploads/2019/07/Screenshot-2019-07-12-at-20.58.10.png)

If you still encounter the same issue add the Lombok to classpath as below:

![](https://eignatik.space/wp-content/uploads/2019/07/Screenshot-2019-07-12-at-20.59.04.png)

### Inability to start the application

If you encounter inability to start the project due to error with "heap size" kind of things, you need to adjust the memory allocated for Java process in run configuration in IDEA. (desc will be later) 