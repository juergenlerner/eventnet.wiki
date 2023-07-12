You tried to apply eventnet (or eventnet.hyper) in your own project, or just to repeat the illustrative analyses from the tutorials, **but it did not work.**

This page tries to go systematically over typical sources of error and tries to suggest solutions. For most parts of this page we use `eventnet` and `eventnet.hyper` interchangeably. We point out explicitly when we refer to a specific one of these two versions of the software. We assume that you are at least familiar with the [first steps tutorial](https://github.com/juergenlerner/eventnet/wiki/First-steps-(tutorial)), or with the [RHEM first steps tutorial](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)) if your interest is in applying RHEM.

## Recommendation: start eventnet from the command line

In general, eventnet can be started from a command line (e.g., `java -jar eventnet-x.y.jar`) or by double-clicking on the JAR file. However, when you start it from the command line, you will get more detailed error messages which can help a lot in tracing down the errors.

On **Windows** click on the start menu and type `cmd` in the search field. Then click on the suggested "console" app. Alternative names include "terminal", "shell", or "power shell". Alternatively, search for these terms in the Internet. A window with a usually black background opens in which you can type commands. On **MacOS** or **Linux** search for any of the terms "console", "terminal", "shell" - or just start it, if you know how.

It is often easier if the eventnet JAR file, the configuration file, and the data file (CSV) are all in one directory and if you change the console's working directory to that directory. Use the command `cd <directory name>`.

The next few sections go through possible problems with java and are only relevant if you could not start eventnet at all (e.g., the eventnet GUI does not open at all). If you can open the eventnet GUI (but other things do not work), you may directly jump to the section on [processing an eventnet configuration](https://github.com/juergenlerner/eventnet/wiki/Troubleshooting-(help)#processing-an-eventnet-configuration).

## Ensure that java is installed

Eventnet is written in java and needs the <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">java runtime environment (JRE)</a>, Java 8 or higher. You may also search for "`download java runtime environment <my operating system>`" for other possibilities to get the JRE.

Type the command `java -version` in the console. The version should be 8 or higher (might also be denoted as jdk 1.8.) If you get an error message saying that the command `java` is unknown or misspelled, go through the installation process of the JRE again. (Up to now the problem has not yet anything to do with eventnet.)

## Permission to start an unsigned app

Even if the JRE is installed, your system might still prevent the execution of the eventnet JAR file. This will usually happen on a computer running MacOS since eventnet is not signed by any certificate from Apple. Search for "MacOS run unsigned app" to see how you can allow the execution of eventnet.

If your computer is administrated by someone else (e.g., system administrator), it might be that you cannot run an unsigned app. In this case, ask your system administrator, or use eventnet on a different computer (e.g., private laptop).

## Starting eventnet

Once the points above have been solved, it should be possible that you start eventnet. The command `java -jar eventnet-x.y.jar` or `java -jar eventnet.hyper-x.y.jar` should open the eventnet graphical user interface (GUI). If this succeeds, the remaining errors are likely due to problems with reading/writing/locating files, formatting of the input data (CSV file), or with misspecification of the eventnet configuration.

## Processing an eventnet configuration

We assume now that you can open the eventnet GUI. Processing a configuration can be started either by loading a configuration file in the GUI and clicking on the **process** button, or from a command line with a command like `java -jar eventnet-x.y.jar <configuration file name>`. These two ways are essentially equivalent (please still start the GUI from a command line with `java -jar eventnet-x.y.jar` to get more detailed error messages, as discussed above).

We discuss the following symptoms in that order:
* (1) The processing did not produce any output file, or just an empty output file, or an output file that has a header (column labels) but nothing else.
* (2) The processing resulted in some output - but then it crashed or it gets seemingly stuck before processing the entire input. 

If eventnet has processed the entire input, then the progress report (in the console from which you started eventnet and/or in the small window that opened when you clicked the **process** button in the GUI) ends with 
```
DONE
NUMBER OF PROCESSED ITEMS:
...
```
followed by some additional lines giving the number of files, time units, rows of any type, rows containing events of specific types, etc. If no `DONE` appears, then the processing has not ended properly.
* (3) The processing ended properly (the `DONE` appears) but the output does not make sense. For instance, a computed statistic is constantly zero even though a simple argument demonstrates that it has to be non-zero on some instances, or there are no non-events (but there should be), or ...