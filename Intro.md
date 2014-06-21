## Introduction

Time tracking is not fun but has often to be done. Therefore it should be as quick and easy as possible. SimpleTimeTracker tries to provide exactly this: time tracking with as little overhead as possible.

SimpleTimeTracker is for you if you 
- are a freelancer working on different projects for different customers and have to track time you spend on each project
- are working at a company where your boss wants nice numbers to report to customers or to his boss
- work on a private project and want to track how long you worked on feature X
- want to keep time tracking records safe on your harddisk (instead of storing it in the cloud)

## User interfaces
Some people like graphical UIs where they can just click on "start task x now" while others like CLI software because can be scripted or they just have no X server. Therefore, SimpleTimeTracker provides both, an easy to use graphical UI and a CLI interface.

### GUI

If your system is configured to handle .jar files by just (double) clicking them, this is what you get by (double) clicking SimpleTimeTrack.jar after downloading:

![Main window](https://raw.githubusercontent.com/Bytekeeper/SimpleTimeTrack/master/doc/MainApp.png)

If this does not work for one reason or another, see "Running SimpleTimeTrack" below.

#### Tracking times
When you start working on a task, fire up the GUI and enter the description what you are working on in the big input field below the table. To save the entry and close the window, hit CTRL+ENTER or click on "Done". A new entry is created with the current time as start time.
If you work on something else, just open the GUI again, enter the new description and save the entry by clicking "Done" or hitting CTRL+ENTER.
The new entry is saved using the current time as start and the old entry gets the current time as end time.

If you want to take a break, open the GUI again and enter "fin" (without the quotes) as comment. The last item you worked on will get the current time as end time.

#### Reporting
The reporting window currently looks like this:
![Reporting window](https://raw.githubusercontent.com/Bytekeeper/SimpleTimeTrack/master/doc/Reports.png)

It can be opened by clicking on "Show report" in the main window. Clicking on a field in the reporting table, its contents will be copied to the system clipboard for easy pasting into other time tracking applications or where ever you like.

## Running SimpleTimeTrack

### GUI
If (double) clicking SimpleTimeTrack.jar does not work for you, there are other options. 
1. Creating a shortcut on Windows: FIXME: SCREENSHOT of shortcut "java -jar path/to/jar"
2. Creating a shortcut in Gnome: FIXME: SCREENSHOT of shortcut "java -jar path/to/jar"
3. In a command line enter `java -jar path/to/SimpleTimeTrack.jar` and hit ENTER

### CLI
`java -cp path/to/SimpleTimeTrack.jar org.stt.cli.Main` will output a short help text which commands are available

## Features to come

Last but not least, there will be more features:

- Integration of Bugtrackers like [Atlassian Jira](https://www.atlassian.com/de/software/jira) or [Bugzilla](http://www.bugzilla.org/): Using issue titles as comments and pushing tracked times if the Bugtracker used allows it.
- Integration of other time tracking software
- Maybe more reporting options