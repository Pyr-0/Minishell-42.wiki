# to continue, look at the subject too!
which people have great minishells:
- Eric / Davina
- TJensen / Hannes
so, what all needs to be handled:
- lexer: just divide all the tokens -> don't use isalnum, just treat them as normal characters! if you have unclosed quotes, just read them as normal characters!
 
- parser: handle " and ' (double and single quotes), $ (in quotes too, unlike the redirections)
> - maybe already pair into pipes (error: nothing to left or right of pipe), and connect to redirections (error: end of line or pipe to the right of redirection). mayyyyybe we can also already open the heredocs? not sure, would be kind of weird.

- so now we have everything how it should be, and pipe/redirection errors are handled. now, we can start executing, right?
- i guess, first comes input/output creator. not sure if this is parser stuff. we can 

global: exit status
history??????
where to get cmd path?


cat | cat | ls