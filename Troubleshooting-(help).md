You tried to apply eventnet (or eventnet.hyper) in your own project, or just to repeat the illustrative analyses from the tutorials, **but it did not work.**

This page tries to go systematically over typical sources of error and tries to suggest solutions. For most parts of this page we use `eventnet` and `eventnet.hyper` interchangeably. We point out explicitly when we refer to a specific one of these two versions of the software. We assume that you are at least familiar with the [first steps tutorial](https://github.com/juergenlerner/eventnet/wiki/First-steps-(tutorial)), or with the [RHEM first steps tutorial](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)) if your interest is in applying RHEM.

## Recommendation: start eventnet from the command line

In general, eventnet can be started from a command line (e.g., `java -jar eventnet-x.y.jar`) or by double-clicking on the JAR file. However, when you start it from the command line, you will get more detailed error messages which can help a lot in tracing down the errors.

On **Windows** click on the start menu and type `cmd` in the search field. Then click on the suggested "console" app. Alternative names include "terminal", "shell", or "power shell". Alternatively, search for these terms in the Internet. A window with a usually black background opens in which you can type commands. On **MacOS** or **Linux** search for any of the terms "console", "terminal", "shell" - or just start it if you know how.

It is often easier if the eventnet JAR file, the configuration file, and the data file (CSV) are all in one directory and if you change the console's working directory to that directory. Use the command `cd <directory name>`.

The next few sections go through possible problems with java and are only relevant if you could not start eventnet at all (e.g., the eventnet GUI does not open at all). If you can open the eventnet GUI (but other things do not work), you may directly jump to

## Ensure that java is installed

Eventnet is written in java and needs the <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">java runtime environment (JRE)</a>, Java 8 or higher. You may also search for "`download java runtime environment <my operating system>`" for other possibilities to get the JRE.

Type the command `java -version` in the console. The version should be 8 or higher (might also be denoted as jdk 1.8.) If you get an error message saying that the command `java` is unknown or misspelled, go through the installation process of the JRE again. (Up to now the problem has not yet anything to do with eventnet.)

## Permission to start an unsigned app

Even if the JRE is installed, your system might still prevent the execution of the eventnet JAR file. This will usually happen on a computer running MacOS since eventnet is not signed by any certificate from Apple. Search for "MacOS run unsigned app" to see how you can allow the execution of eventnet.

If your computer is administrated by someone else (e.g., system administrator), it might be that you cannot run an unsigned app. In this case, ask your system administrator, or use eventnet on a different computer (e.g., private laptop).

## Starting eventnet

Once the points above have been solved, it should be possible that you start eventnet. The command `java -jar eventnet-x.y.jar` or `java -jar eventnet.hyper-x.y.jar` should open the eventnet graphical user interface (GUI). If this succeeds, the remaining errors are likely due to problems with reading/writing/locating files, formatting of the input data (CSV file), or with misspecification of the eventnet configuration.

## Processing an eventnet configuration


