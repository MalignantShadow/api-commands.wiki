Command Managers are the objects that store commands. Using a `CommandManager` reference, you can add commands and dispatch them at any time.

# Command Senders
`CommandSender` is a simple class that represents who sent a command. If you'd like, you can even extend the class to override the `print(String)` and `printErr(String)` methods to print messages to the sender in a custom way (for example, [BukkitCommandSender](//www.github.com/MalignantShadow/api-bukkit/blob/master/src/info/malignantshadow/api/bukkit/commands/BukkitCommandSender.java)) By default, the methods simply print to `System.out` and `System.err`, respectively. 

# Creating Commands
To create a simple command you can use `new Command(name, description, aliases)`, but there is a lot more to it than that. Commands also need arguments (usually). To learn how to fully take advantage of a commands features, head over to the [[Creating a Command]] page.

# Adding Commands
Commands are added using the `push` method. The method returns the same `CommandManager` that it was called from, so you can repeatedly add commands, like so:

```java
CommandManager commands = new CommandManager()
    .push(myCommand1)
    .push(myCommand2)
    .push(myCommand3)
    .push(myCommand4);
```

# Dispatching a Command
There are a few ways to dispatch a command. The simplest way to do so is by using the `dispatch(sender, fullCommand)`:

```java
// Assuming we have the commands:
// cookie eat <type>
// cookie bake <type> [amount]

CommandManager commands = new CommandManager();
// ...
commands.dispatch(new CommandSender(), "cookie eat chocolate-chip");