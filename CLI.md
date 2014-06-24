## Available commands
**on**  
`on [comment] [timespec]` creates a new time tracking item with the current time as start time and the given comment. To write multi line comments, just add \\n where the line break should be (two backslashes to escape the backslash for the used shell). 

`timespec` can be one of `X [min|s|h] ago`, `since [HH:mm:ss|HH:mm]` or `[from] HH:mm[:ss] to HH:mm[:ss]`

Examples:  
`stt on my long multiline\\ncomment`  
`stt on chess with Napoleon since 14:33`  
`stt on chess with Napoleon 20 min ago`  
`stt on chess with Napoleon 2 h ago`  
`stt on chess with Napoleon from 12:00 to 14:00`  
`stt on chess with Napoleon 13:30:25 to 15:12:21`  

**report**  
`report [X days|string] [long]` shows all tracked times for the current day grouped by their comment. If you want all times of the last 11 days, `report 11 days` would do the trick. `report chess` would output only tracked times where the comment contains "chess"
If parameter `long` is given (it has to be the last one in the line), then output will not be truncated to the value specified in the config file

Examples:  
`stt report`  
`stt report chess`  
`stt report 12 days`  
`stt report 12 days long`  

**search**  
`search` will output all comments ordered from newest to oldest. This is most (only?) useful for autocompletion of comments

Examples:  
`stt search`

**fin**  
`fin [at time]` stop tracking time for the current time tracking element. This sets the end time of the element to the current time. If `time` is given, it is used as end time of the element.

Examples:  
`stt fin`  
`stt fin at 18:00`  

## Remarks
Each command can be abbreviated as long as it is not ambiguous. This means that you can write `stt f` instead of `stt fin`.

The examples above assume that you created a script named "stt" which calls the CLI of SimlpeTimeTrack.