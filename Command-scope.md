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