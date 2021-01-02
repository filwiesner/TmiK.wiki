> Only available in pre-release version 0.1.0-exp1 and higher
### Intro
**TmiK** provides Command scope which helps with structuring command patterns. You can initialize it using `commands()`
function with command mark as `char` parameter.

```kotlin
commands('!') {
    // Command scope context
}
```


### Structure
Command hierarchy can be structured by invoking `Strings` like this:
```kotlin
commands('!') {
    "help" {
        // Command scope with "help" pattern
    }
}
```
This structure will give us one "!help" command.  
As with rest of **TmiK** library, everything can be composed. Here we can declare other patterns inside `"help"` context
to extend the command.

```kotlin
// Command scope with ! as command mark
"help" {
    "uptime" {}
    "subs" {}
}
```

This structure will give us 3 possible commands: `!help`, `!help uptime` and `!help subs`
### Listeners
Of course why would we make such structure if we couldn't listen and react to those commands. **TmiK** supports two ways
how to listen to messages which match given command pattern.

First one is `onReceive`:
```kotlin
"help" {
    onReceive { // We can use context of UserContext<TextMessage> to respond
        sendMessage("Sorry, can't help you")
    }
}
```

In this case we have just one command so writing this much code for it is not really good-looking. That's why **TmiK**
provides second and shorter syntax for listening to commands. Following code is identical to the previous one.

```kotlin
"help" receive {
    sendMessage("Sorry, can't help you")
}
```

And we can mix these methods together if we need to

```kotlin
"help" {
    onReceive { print("!help") }
    "uptime" receive { print("!help uptime") }
    "subs" receive { print("!help subs") }
}
```


### Pattern matching
Commands re not just predefined words we listen to, they have also parameters. Sometimes we want them, sometimes they
are optional. Other times we don't know how many parameters does user apply or we want certain amount of options.
Let's try to address all of these problems.

> Every parameter is separated using space. So `{parameter name}` is actually path consisting of two words which
>are `{parameter` and `name}`

#### Path
Most likely every command has its name or abbreviation. These required parts of message/command are called
`path`. You can see plenty of examples in the [Structure](#structure) part of this text.

#### Required parameters `{}`
Required parameters are used when we need user to give us some piece of information. They are defined using
`{}` parentheses with a name inside them.

Hello World example would look something like this:
```kotlin
// Let's assume we are in context of CommandScope and the command mark is '!'. 
// (will be same every time unless stated otherwise)

"hello {world}" receive { parameters ->
    sendMessage("Hello ${parameters["world"]}")
}
```

So to a message *"!hello bot"* it would reply *"Hello bot"* but *"!hello"* wouldn't trigger anything.

> Bear in mind that commands are not exclusive. When having two commands `"hello {world}"` and `"hello {developer}"`
>and receiving message, both command listeners would trigger.

#### Optional parameters `[]`
When we don't *need* user to give us some information, we use optional parameters defined with `[]` parentheses.

The syntax follows the same style as before. Here is *good night* command where user can specify a target:

```kotlin
"gn [target]" receive { parameters ->
    val target = parameters["target"] ?: "everyone"
    sendMessage("Good night $target GivePLZ \uD83D\uDC9B")
}
``` 
We could write *"!gn user123"* to wish someone good night but in this instance we could just omit the target and write
only *"!gn"*, and the bot would wish everyone good night.


#### Vararg parameter `<>`
Some commands require text of variable length and for this use case there is vararg parameter. It can only be used at
the end of the pattern.
> Vararg is optional so no text is also valid. For this reason make sure that your parameter exists

Example:
```kotlin
"poll create <description>" receive { parameters ->
    val description = parameters["description"]
    sendMessage(
        if(description == null)
            "Poll has to have a description"
        else
            "Poll $description crated"
    )
}
```
The poll name in this example could consist of multiple words, e.g *"!poll create Poll about next stream subject"*

#### Choice parameter `||`
Choice parameter doesn't hold any value but gives user a choice of multiple valid paths, e.g for shortening frequently
used commands.

```kotlin
"|songrequest,sr| {link}" receive { parameters ->
    val link = parameters["link"]
    val name = getSong(link)
    sendMessage("Song $name added to queue")
}
```
Both "!sr https://link" and "!songrequest https://link" will trigger the command. 