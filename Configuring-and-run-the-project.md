# Prerequisite  

1. Java installed not older than 11th version.
1. Community or Ultimate version of Intellij IDEA.
1. Installed and configured git
1. Installed Lombook Plugin for IDEA
1. Installed and configured NPM

Advice: allocate for IDEA at least 2 GB of RAM (using VM Options under Help / Edit custom VM options: `-Xmx2048m` `-Xms512m` - IDEA restart might be required)  

# Steps to configure project

## Downloading the back-end project 

If you are not planning to code in Java on back-end you still need to clone and run the back-end project. It is required to have a connection between application especially if you are testing some functionality that requires authentication, or some fetches from back-end.  

Using console
1. navigate to the place you want to store the project
1. `git clone https://github.com/eignatik/petpool.git` (note: directory `petpool` will be created automatically)
1. proceed to "configure the project"

Using IDEA 
1. open IDEA
1. in the project viewer select "checkout from VCS" and select "import from GitHub" and put there a link `https://github.com/eignatik/petpool.git`

## Configure the project

Probably after importing the project you will see a Gradle pop-up in the right bottom corner of the screen.
You can choose "Enable auto import" or "Import changes". In case of the second option you will need to make import manually again when new dependencies added.
 
![](https://docs.geotools.org/latest/userguide/_images/auto_import.png) 

## Run the back-end project

### Configure local data base instance

As we have a remote data base connection configured by default you need to create a local data base instance if you don't want to create some impact on others (or get some).

Follow this instruction to configure local data base with MySQL Server.

If you are using Linux or Mac OS probably mysql is already installed as a part of the core packages. You can check it via terminal `mysql --version`, or `Whereis mysql`. If you found it installed you can skip MySQL installation process and proceed to the data base configuring directly.

#### MySQL installation
1. Go to the official MySQL web-site: [click here to proceed](https://dev.mysql.com/downloads/)
1. Download and install MySQL Community Server for your OS
1. * Optionally you can download MySQL Workbench as a RDBMS (not everyone likes terminals we get it)

*Note:* Oracle forces you to issue the Oracle account if you want to download any product. 

!!!**Install MySQL Server following a set-up wizard. When the wizard asks you about encryption pick up the "Use legacy encryption" option.**

#### MySQL run and configure

**Mac OS**
If you are using Mac OS you are the most lucky guy as you can start server with Mac OS preferences.
Go to Preferences, and on the dashboard you can notice MySQL icon on the bottom. Press it and you will see the instances active. Refer to link [LINK](https://tableplus.io/blog/2018/10/how-to-start-stop-restart-mysql-server.html) for details.

**Windows and Linux**
It's a bit more complicated but you can refer to the same link for details [LINK](https://tableplus.io/blog/2018/10/how-to-start-stop-restart-mysql-server.html) for details.
Run `mysqld` and will start the server.

**Common steps**
1. Pick up the data base name and consider it as <DB_NAME>
1. Run `mysql -uroot -p<passoword>`
1. Create new DB using a command in mysql console `CREATE DATABASE <DB_NAME>;`
1. Run command `USE <DB_NAME>` in mysql console
(Refer to [detailed instruction](https://www.a2hosting.com/kb/developer-corner/mysql/managing-mysql-databases-and-users-from-the-command-line))

That's all. Now when the database instance is up and running you can connect to your new database.
Connection details will be: 

`jdbc:mysql://localhost:3306/<DB_NAME>`

Use `root` and root's password for db (it's just a local database for testing, no need to create a user).

**Encrypt the password**

To use data base you also need to encrypt the database password using a dedicated Gradle task for that: [instruction](https://github.com/eignatik/petpool/wiki/Passwords-encryption)
Encrypt your password and consider it as <ENC_PASSWORD>.

#### Configure project with local data base

Create a file in `src/resources/` with name `environment-local.properties`
Place the following properties in there. Keep in mind that you need substitute all <THIS_KIND_VARS> there:

```
db.url=jdbc:mysql://localhost:3306/<DB_NAME>?autoReconnect=true&useUnicode=true&characterEncoding=UTF-8&serverTimezone=UTC&useSSL=true&verifyServerCertificate=false
db.name=<DB_NAME>
db.user=root
db.password=<ENC_PASSWORD>
db.hibernateHbm2ddlAuto=create-drop
```

Don't try to commit this file anyhow. It's in a gitignore file and dedicated only for local usage as it overrides the actual db configuration.

### Run application

[Ensure that you configured encryption keys](https://github.com/eignatik/petpool/wiki/Configure-encryption-keys-for-application)

Try to run Application class. If it started you are lucky one!
It should launch application and start tomcat container on the port 8080.
Check the log.

**What if it didn't?** 

![](https://eignatik.space/wp-content/uploads/2019/07/Screenshot-2019-07-12-at-21.15.51.png)

Analyse the error log. Probably you have wrong version of Java. Try to configure IDEA to use latest Java version (not earlier than 11th version).

 Contact us if you experience issues.

## Configure a Front-end project

### Downloading the Front-end project

Even if you are not planning to work as a full stack or front-end developer it's required to have front-end project downloaded and ready for running as it will be needed during development and debugging.

Using console:

1. navigate to the directory where you are planning to store the project
1. clone the project `git clone https://github.com/eignatik/petpool-ui.git`
1. proceed to "launching" step

Using IDEA/WebStorm 

1. create new project from Git
1. enter the URL `https://github.com/eignatik/petpool-ui.git`
1. finish creating new project

### Launching front-end project

There are two ways to launch the client. 
* If you din't want to open front-end project in IDE, you can just navigate to the project folder via terminal `cd <PATH-TO-PROJECT>/petpool-ui` and then run a command `npm run start`. It will launch the client from the console and a browser window will be open.
* Using IDEA or WebStorm you can create a run configuration for npm (refer to the step "launch the Node project with IDEA/WebStorm")

When you launched the project it automatically configured for local instance of the back-end launched on the port 8080. 
If you have launched the back end app already, after proceeding to Dashboard page you will see `Server status: up&running` or error if there is no connection between the front-end and back-end applications.

### Launch the Node project with IDEA/WebStorm

Follow the instruction according to screenshots

After you create the project you need to create a project configuration as per the image below:

![](https://eignatik.space/wp-content/uploads/2019/07/Screenshot-2019-07-29-at-17.36.31.png)

Create new run configuration for specific framework/tool (npm per instance)

![](https://eignatik.space/wp-content/uploads/2019/07/Screenshot-2019-07-29-at-17.36.42.png)

Fill all the settings as below:

![](https://eignatik.space/wp-content/uploads/2019/07/Screenshot-2019-07-29-at-17.36.55.png)

Now, after saving changes you are eligible to run npm project using IDEA/WebStrorm using default GUI buttons:

![](https://eignatik.space/wp-content/uploads/2019/07/Screenshot-2019-07-29-at-17.37.10.png)

# Helpful notes

## Lombok doesn't work

You may encounter the issue that Lombok annotations don't work in your project at all. It's know issue, don't panic. All you need to do is to turn on Lombok annotation processor in IDEA preferences. 

Go to IDEA preferences / Build execution.. / Compiler / Annotation Processor

Enable the option "enable annotation processing" as below:

![](https://eignatik.space/wp-content/uploads/2019/07/Screenshot-2019-07-12-at-20.58.10.png)

If you still encounter the same issue add the Lombok to classpath as below:

![](https://eignatik.space/wp-content/uploads/2019/07/Screenshot-2019-07-12-at-20.59.04.png)

## Inability to start the application

If you encounter inability to start the project due to error with "heap size" kind of things, you need to adjust the memory allocated for Java process in run configuration in IDEA. (desc will be later) 

## Exception about placeholders 

```
Caused by: java.lang.IllegalArgumentException: Could not resolve placeholder 'encryption.key' in value "${encryption.key}"
``` 

or 

```
Caused by: java.lang.IllegalArgumentException: Could not resolve placeholder 'security.encryptionKeyJwt' in value "${security.encryptionKeyJwt}"
```

[Ensure that you configured encryption keys](https://github.com/eignatik/petpool/wiki/Configure-encryption-keys-for-application)