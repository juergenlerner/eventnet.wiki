You tried to apply eventnet (or eventnet.hyper) in your own project, or just to repeat the illustrative analyses from the tutorials, **but it did not work.**

This page tries to go systematically over typical sources of error and tries to suggest (a) solution(s). For most parts of this page we use `eventnet` and `eventnet.hyper` interchangeably. We point out explicitly when we refer to a specific one of these two versions of the software. We assume that you are at least familiar with the [first steps tutorial](https://github.com/juergenlerner/eventnet/wiki/First-steps-(tutorial)).

## Recommendation: start eventnet from the command line

In general, eventnet can be started from a command line (e.g., `java -jar eventnet-x.y.jar`) or by double-clicking on the JAR file. However, when you start it from the command line, you will get more detailed error messages which can help a lot in tracing down the error.

On **Windows** click on the start menu and type `cmd` in the search field. Then click on the suggested "console" app. Alternative names include "terminal", "shell", or "power shell". Alternatively, search for these terms in the Internet. A window with a usually black background opens in which you can type commands. On **MacOS** or **Linux** search for any of the terms "console", "terminal", "shell" - or just start it.

It is often easier if the eventnet JAR file, the configuration file, and the data file (CSV) are all in one directory and if you change the console's working directory to that directory. Use the command `cd <directory name>`; use `cd ..` to move one directory higher.