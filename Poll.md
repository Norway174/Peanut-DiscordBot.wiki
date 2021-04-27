Creates a poll where all users can vote. Default time: 1 minute. `[Usability: Everyone]`

### Command:  

    #poll [Time] <Question> [Option 1] [Option 2] [Option 3] ...

`[]` = Optional parameter.  
`Time` = If omitted, it will default to 1 minute. Don't start your question with a number if you plan on omitting it. But if you do plan on starting your question with a number, just put a 1 first for the default time of 1 minute.  
`<question>` = Required text for the question. Start a new line with Shift + Enter to add your options. One option per line.
`[Option x]` = If no options are added, the poll will be a simple Yes/No. But if options are added, you can specify which reaction corresponds to that option by starting the line with said emote.

### Examples:  
     #poll Am I cool?

Will start a default poll for one minute, with a check mark, or a cross.  


     #poll 60 Do you want to build a snowman?  
     👍 Yes    
     👎 No    
     🧷 Maybe  

Will ask a multi question poll for an hour, with three options.   