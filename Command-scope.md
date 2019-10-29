> Only available in pre-release version 0.1.0-exp1 and higher
### Intro
**TmiK** provides Command scope which helps with structuring command patterns. You can initialize it using `commands()` function with command mark as `char` parameter.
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
As with rest of **TmiK** library, everything can be composed. Here we can declare other patterns inside `"help"` context to extend the command. 
```kotlin
// Command scope with ! as command mark
"help" {
  "uptime" {}
  "subs" {}
}
```
This structure will give us 3 possible commands: `!help`, `!help uptime` and `!help subs`
### Listeners
Of course why would we make such structure if we couldn't listen and react to those commands. **TmiK** supports two ways how to listen to messages which match given command pattern.  
  
First one is `onReceive`:
```kotlin
"help" {
  onReceive { // We can use context of UserContext<TextMessage> to respond
    sendMessage("Sorry, can't help you")
  }
}
```
In this case we have just one command so writing this much code for it is not really pretty. That's why **TmiK** provides second and shorter syntax for listening to commands. Following code is identical to the previous one.
```kotlin
"help" receive {
  sendMessage("Sorry, can't help you")
}
```
Of course we can mix these methods together if we need to
```kotlin
"help" {
  onReceive { print("!help") }
  "uptime" receive { print("!help uptime") }
  "subs" receive { print("!help subs") }
}
```
### Pattern matching
Commands re not just predefined words we listen to, they have also parameters. Sometimes we want them, sometimes they are optional. Other times we don't know how many parameters does user apply or we want certain amount of options. Let's try to address all of these problems.

> Every parameter is seperated using space. So `{parameter name}` is actually path consisting of two words which are `{parameter` and `name}`

#### Path
Most likely every command has it's name or abbreviation. These required parts of message/command are called `path`. You can see plenty of examples in the **Structure** part of this text.

#### Required parameters
Required parameters are used when we need user to give us some piece of information. They are defined using `{}` parentheses with a name inside them.  
Hello World example would look something like this:
```kotlin
// Let's assume we are in context of CommandScope and the command mark is '!'. 
// (will be same every time unless stated otherwise)

"hello {world}" receive { parameters ->
  sendMessage("Hello ${parameters["world"]}")
}
```
So on writing "!hello bot" it would reply "Hello bot".  

> Bear in mind that commands are not exclusive. When having two commands `"hello {world}"` and `"hello {developer}"` and receiving message, both command listeners would trigger.

#### Optional patterns
When we don't *need* user to give us some information, we use optional parameters defined with `[]` parentheses.  
  
TODO