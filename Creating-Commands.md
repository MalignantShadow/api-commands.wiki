[Examples](//www.github.com/MalignantShadow/api-commands/tree/master/examples)

Commands are objects that have a name, some aliases, a description, arguments, a handler, and optionally sub-commands.

# Creating
`new Command(name, description, aliases)`. Aliases are optional, but a name is required an a description of the command is recommended.

If you are creating commands dynamically, you can leave the alias out and add an alias later with `withAlias(alias)`.

Methods:
* `withAlias` - And an alias
* `withArg` - Add an argument (see below)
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

## Argument Types
Custom argument types can be defined by creating a method that takes a single String argument and returns an Object. If the input is invalid in any way, then `null` should be returned. There are three ways to make argument types:

### Creating an instance of `Argument.Type`
```java
public class PlayerArgumentType implements Argument.Type<Player> {

    //the argument is the name of the player
    public Player getValue(String input) {
        List<Player> allPlayers = Game.getPlayers();
        for(Player p : allPlayers)
            if(p != null && p.getName().equals(input))
                return p;
        
       return null;
    }

}
```

### Lambda Expression
You can achieve the same effect by either creating a variable:

```java
public static final Argument.Type<Player> PLAYER = (input) -> {
    List<Player> allPlayers = Game.getPlayers();
    for(Player p : allPlayers)
        if(p != null && p.getName().equals(input))
            return p;
        
    return null;
};
```

or by supplying the expression directly as an argument:

```java
//...
.withArg(new Argument("player", "The player you wish to kill")
    .withAcceptedTypes(input -> {
        List<Player> allPlayers = Game.getPlayers();
        for(Player p : allPlayers)
            if(p != null && p.getName().equals(input))
                return p;
        
       return null;
    }));
```

### Method Reference
The final way to create an argument type is by using a method reference.

Assume with have the following method in a `Game` class:
```java
public static final Player getPlayer(String name) {
    List<Player> allPlayers = Game.getPlayers();
    for(Player p : allPlayers)
        if(p != null && p.getName().equals(input))
            return p;
        
    return null;
}
```
We can now do the same as the above example that used a lambda expression, except we supply a method reference instead:
```java
//...
.withArg(new Argument("player", "The player you wish to kill")
    .withAcceptedTypes(Game::getPlayer));
```

## Predefined Types
There already a few types defined for you. These include (but are not limited to):
* `ArgumentTypes.STRING` - By default, this is the only allowed type. Nothing happens with the input, it is simply returned.
* `ArgumentTypes.BOOLEAN` - `"true"`, `"on"` and `"yes"` will return `true`, while `"false"`, `"off"` and `"no"` will return `false`. Any other value will return `null`. This is case-insensitive.
* `ArgumentTypes.INT` - If `Integer.parseInt(input)` does not throw an exception, the value is returned, otherwise, `null` is returned
* `ArgumentTypes.DOUBLE` - If `Double.parseDouble(input)` does not throw an exception, the value is returned, otherwise, `null` is returned
* `ArgumentTypes.NUMBER` - `ArgumentTypes.INT` will be tried first; if that doesn't work, `ArgumentTypes.DOUBLE` will be tried. If neither works, `null` is returned.
* `ArgumentTypes.enumValue()` - Look through an array enum values (e.g. `.values()`) and see if the input matches the enum value's name (case-insensitive by default) or it's aliases (if it implements [Aliasable](//www.github.com/MalignantShadow/api-util/blob/master/src/info/malignantshadow/api/util/aliases/Aliasable.java))