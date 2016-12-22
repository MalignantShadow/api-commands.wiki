Commands are objects that have a name, some aliases, a description, arguments, a handler, and optionally sub-commands.

# Creating
`new Command(name, description, aliases)`. Aliases are optional, but a name is required an a description of the command is recommended.

If you are creating commands dynamically, you can leave the alias out and add an alias later with `withAlias(alias)`.

Methods:
* `withAlias` - And an alias
* `withArg` - Add an argument
* `withHandler` - Set the handler
* `withExtra` - Set the display for the extra arguments
* `withSubCommands` - Set the sub-commands

## Adding Arguments
Arguments are created with a name, an optional display, and a boolean flag representing whether or not the argument is required: `new Argument(name, display, required)` If a display is given (and not null/empty) then that string will be used for help listings.

Methods:
* `withAcceptedTypes` - Set the accepted types for the argument
* `withDefault`- Set the default value for the argument
* `thatMayBeNull` - Allow the argument to have a null value. (By default, arguments cannot have null values after parsing)
* `thatMightBeNull` - Possibly allow the argument to have a null value