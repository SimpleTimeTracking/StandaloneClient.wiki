## Available commands
**on**  
`on [comment] [timespec]` creates a new time tracking item with the current time as start time and the given comment. To write multi line comments, just add \\n where the line break should be (two backslashes to escape the backslash for the used shell). 

Examples:  
`stt on my long multiline\\ncomment`  
`stt on chess with Napoleon since 11:00`  

**report**  
`report [timespec|string]` 

**search**  
`search`

**fin**  
`fin`

Each command can be abbreviated as long as it is not ambigious. This means that you can write `stt f` instead of `stt fin`.