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

We assume now that you can open the eventnet GUI. Processing a configuration can be started either by loading a configuration file in the GUI (or putting together the configuration in the GUI from scratch) and clicking on the **process** button, or from a command line with a command like `java -jar eventnet-x.y.jar <configuration_filename>`. These two ways are essentially equivalent (please still start the GUI from a command line with `java -jar eventnet-x.y.jar` to get more detailed error messages, as discussed above). The problems discussed below may appear when processing an example configuration from the tutorials, or when processing your own configuration.

The following symptoms may indicate that something does not work properly.
* (1) The configuration file cannot be loaded into the GUI.
* (2) The processing did not produce any output file, or just an empty output file, or an output file that has a header (column labels) but nothing else.
* (3) The processing resulted in some output - but then it crashed or it gets seemingly stuck before processing the entire input. 

If eventnet has processed the entire input, then the progress report (in the console from which you started eventnet and/or in the small window that opened when you clicked the **process** button in the GUI) ends with 
```
DONE
NUMBER OF PROCESSED ITEMS:
...
```
followed by some additional lines giving the number of files, time units, rows of any type, rows containing events of specific types, etc. If no `DONE` appears, then the processing has not ended properly.
* (4) The processing ended properly (the `DONE` appears) but the output does not make sense. For instance, a computed statistic is constantly zero even though a simple argument demonstrates that it has to be non-zero on some instances, or there are no non-events (but there should be), or ...

In the following we go through some possible sources of errors that might lead to these symptoms.

## The configuration file cannot be loaded into the GUI

An eventnet configuration is written in XML, however, the filename suffix does not matter for eventnet. A usual suffix for XML files is `.xml`, but some email servers seem to block such files, which makes it more inconvenient to share them. Moreover, word processing software (such as MS Word, Open Office Writer, Libre Office Writer) often tries to interpret XML files, or search for layout information. Such problems can be avoided by using the filename suffix for plain text files: `.txt`. 

Such a configuration file (with the suffix `.txt`) can be opened and edited with word processing software. However, it must not be saved in a formatted document format (such as `.docx`, `.odt`, etc) but it must be saved as plain text file (`.txt`). I use a text editor called [Emacs](https://www.gnu.org/software/emacs/) (available for all common operating systems) to open, read, edit, and save eventnet configuration files, which works fine and can even recognize and highlight formatting errors in XML files (provided that the filename suffix is `.xml`).

XML has a specific syntax which is too complex to be discussed here. If the configuration file is not wellformed, it cannot be opened or processed in eventnet. This will be revealed in an error message in the console from which you execute the command `java -jar eventnet-x.y.jar <configuration_filename>`. In will also result in an error message in the console if you open the (malformed) configuration file in the eventnet GUI - provided that you've started the GUI via `java -jar eventnet-x.y.jar` (not by double-clicking on the JAR file).

## Directories and files

It might be that the directory of the input (CSV) files (or their filenames), or the output directory is misspecified. In the configuration files from the eventnet tutorials, the input directory is most often specified as a single dot (`.`) which represents the current working directory, which is the working directory of the console in which you typed `java -jar eventnet-x.y.jar`. It is also possible to specify a directory via a so-called "absolute path", such as `C:\Users\my_username\my_data_directory`. The given filenames (or input sub-directory names) are then appended to this "input base directory". A similar remark applies to the "output base directory". When processing a configuration, the first few lines in the progress report give the output base directory, as an "absolute path", and the directory and name of the first input file (CSV file), again as an absolute path. You may check whether these directories and filenames, as reported by eventnet, are correct. If not, update them in the configuration, change the working directory, or move the files - whatever seems most appropriate.

Even if the directory names and filenames are correct, it might be that eventnet has no permission to read (the input files) or to create and write (the output files). This is a tricky issue that is dependent on the specific computer, operating system, and settings. In most operating systems there is a user home directory, or user document directory, or download directory, which might be the most prone to be readable and writable.

You can check whether eventnet can read at least the first input file in the "files" tab in the eventnet GUI. If a small excerpt of a table is displayed under **csv settings** and above **output base directory**, it can read the first input file. If no table appears, then either it cannot read the first input file, or the csv settings are misspecified (see below). You can check whether eventnet can create and write to the output file(s) after clicking on the **process** button and then looking with a file browser in the output directory. Even if the processing crashes or gets stuck, it should still create a number of output files equal to the number of eventnet "observation generators" (see the tutorials) in the configuration.

## Formatting of the CSV files

If directory and file names are correct and files are readable - but still no excerpt of a table, or a malformed table, is displayed (see above) - it might be that eventnet cannot understand the formatting of the CSV input file. First, the **delimiter** and, if needed, the **quote character** need to be set correctly. If this does not fix the problem, the issue becomes tricky. It might be that the file encoding is not understandable by eventnet - but this is hard to even see, or change. You might try to open the CSV file in some software for statistical analysis or data analysis, such as in the [R software for statistical computing](https://www.r-project.org/) via the command `read.csv()`, check whether it reads the table correctly, and then write it out into a new file (e.g., `write.csv()` in R). This might fix issues with the encoding - or you might see that the file is also not readable by other software.

## Processing crashes, gets stuck, or produces an empty output file

Assuming now that the input file can be read properly (the preview table is displayed, see above) and eventnet can create and write to the output file(s), there might still be some errors in the configuration. Next we try to find possible sources of errors that could lead to a processing that crashes, gets stuck (the progress report does not advance anymore), or produces an output file with no rows, except perhaps the header.

Every event (that is, row in the input table) needs to specify a non-empty **source** and a **target** - even if the row represents a "dummy event" that sets a node level attribute or if the row specifies a participant in an undirected hyperevent. In such cases, the source and the target column contain the same node id, that is, the row specifies a "loop", and the respective event type specification (in the "events" tab) has to **allow loops**. Eventnet removes leading and trailing whitespace characters (e.g., space and tab) from the node ids given in input file. If this results in the empty string for either the source id or the target id, the respective row is ignored. 

If a column for the event **WEIGHT** is specified in the "events" tab (that is, if the weight is not "implied"), then these entries in the input file have to represent decimal numbers. To the best of my knowledge, the decimal separator (if any) always has to be a dot (`.`), and not a comma. Moreover, commas separating thousands from millions from billions should not be used. A decimal number might look like `1234.987`, or `1.0`, or even without a decimal separator, like `12`. It might also use "scientific notation", like `3.7e5` (which means moving the decimal point five digits to the right), or `1.0e-7` (which means moving the decimal point seven digits to the left). But no other sophistication is possible. If an entry in the weight column cannot be interpreted as a decimal number, the respective row is ignored.

The formatting of the entries representing the event **TIME** depend on the given **time format type** (see the "time" tab and, for instance, the [basic tutorial](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial)). The simplest format is **INTEGER** in which case the entries must be interpretable as integers (no decimal point, not even `.0`). Another common format is **DATE_TIME**, which are strings like `2023-07-18 16:46:21`, or `18.07.2023` or `07/18/2023`. In this case a **time format pattern** has to be specified - see the [basic tutorial](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial) and/or a rather lengthy [treatment on all possible time format patterns](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html). An entry that cannot be interpreted as a date/time according to the given pattern will likely cause the processing to crash. At the very least, the respective row would be ignored. 

All rows in the input file have to be **ordered in time** from older to younger events when going through the file from top to bottom. Consecutive rows may have the same time - but it must never be the case that an older event is listed afer a younger event. This would cause the processing to stop (or crash or result in undefined behavior).

If a column for the event **TYPE** is specified, then all different event types (that is, all different character strings in the type column) must be explicitly declared in the configuration. See the "events" tab in the GUI or the `<event.types>` element in the configuration file, which may look like this:
``` XML
  <event.types>
    <type name="edit" implied="false" admits.loops="false" source.node.set="users" target.node.set="articles"/>
    <type name="talk" implied="false" admits.loops="false" source.node.set="users" target.node.set="articles"/>
  </event.types>
```
If the network is a multi mode network, then all event types must declare their source node set and target node set. If an event type is not declared in the configuration, the respective row will be ignored.

A common source of error is that the declaration of some eventnet statistic **refers to an attribute that does not exist** (that is, is not declared in the configuration). This will result in a transparent error message or it will cause the processing to crash. Note that the name and the class of the attribute must match the declaration in the statistic. For instance, if a statistic refers to a node-level attribute called **activity** then it would not help if there is only a dyad-level attribute of that name. Moreover, two attributes in the same configuration must never have the identical name, even if they are from different classes (e.g., node-level vs dyad-level).