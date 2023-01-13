The current command symbol is **```*```**
### notation:
```**``` precede arguments that can be used multiple times  
```[a|b]``` let you select one of the given keywords (here **a** or **b**)  
```[<a>]``` means **a** is optional

### games related:
**```wtp **users```**
- ```users```: are **@** mentions separated by spaces
returns a list of all games[^1] common to all given users. if none is found, a default message is sent.

**```games [update|new|recount] [<message id>]```**
- ```update```: update the content of game selector message[^2] based on ```games.csv``` (stored on the server). automatically launch a recount after completion.
- ```new```: create a new wave of messages based on ```games.csv``` (stored on the server)
- ```recount```: run trough every reactions of the games to updates the roles for users
- ```message id``` is only used by update to select the message to change. if none is given all will be updated

### miscellaneous:
**```help [<command name>]```**
- ```command name``` the name of an existing command

**```ip```**
**restricted access**
returns the **public ip** of the server running the bot

[^1]: the only games considered are those in the ```games.csv``` stored on the server  
[^2]: the messages used by users to select their roles