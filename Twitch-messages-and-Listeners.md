### Events
For each Twitch event (you can see all of them in Twitch [documentation](https://dev.twitch.tv/docs/irc/commands/)) there is `TwitchMessage` class. Every event means different thing and holds different data but every `TwitchMessage` lets you see the `RawMessage` so you don't have to depend on `TwitchMessage` implementation and can look through the data on your own.
> `TwitchMessage` is sealed class. That means that all classes that inherit from it are declared in the same file. Because of this you can use `when` as a statement without need to add `else` branch (exhaustive `when` statement)

### Listeners
`MainScope` provides you `Flow` of all messages. ( Flows are cold streams of data based on Coroutines. For more information see [Kotlin documentation](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-flow/)).  
You can use `onTwitchMessage<X> { // X event received }` to listen to X event (where X inherits from `TwitchMessage`) or you can use one of helper functions. For example `onMessage { }`, `onUserNotice { }` and so on.  
To listen to all messages at once use `getTwitchFlow()` in any scope to receive `Flow` of `TwitchMessages` and listen to it using `collect()`. 
> `collect()` is suspending function that will suspend current thread until there are no messages left to listen to

You may not receice all messages in certain scopes. For example in `channel` scope you will not receive `GlobalUserState` because it has nothing to do with specified channel. Because of this you won't have access to certain helper functions in certain scopes.

### Context
Most of messages have it's own context in which you can react to them. For example `onMessage { }` has `UserContext` which means we can just write `timeout()` to timeout the user or `sendMessage()` without specifying the channel to send message to channel the message came from.