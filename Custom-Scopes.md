## Creating custom Scope
If you need some custom behaviour or you just want to understand how *TmiK* works you can create you own Scope. Each scope must inherit from abstract class `TwitchScope` or other **context scopes**. Context scopes (Channel, User, UserState - ContextScope) give you access to listener helper functions (e.g. `onUserJoin` or `onRoomState`) relevant for given scope. Lets look at how is [ChannelScope implemented](https://github.com/wooodenleg/TmiK/blob/master/src/commonMain/kotlin/com/ktmi/tmi/dsl/builder/scopes/ChannelScope.kt).
### Class definition
```kotlin
class ChannelScope(
    val channel: String,
    parent: TwitchScope,
    coroutineContext: CoroutineContext
) : ChannelContextScope(parent, coroutineContext) {
  // Implementation
}
```
Here we see that each scope needs to know its parent and have [`coroutineContext`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.coroutines/-coroutine-context/). `ChannelScope` has an extra `channel` parameter that specifies name of the channel and is used to simplify sending messages by providing the channel name by default. 
### Override methods
```kotlin
override fun getTwitchFlow(): Flow<TwitchMessage> {
   return super.getTwitchFlow()
     .filter { it.rawMessage.channel == channel.asChannelName }
}
```
We can override two `TwitchScope` methods (`sendRaw`, `getTwitchFlow`). By overriding `sendRaw` we can intercept all messages sent from inside the scope, alter them or even ignore them. By overriding `getTwitchFlow` we can intercept all messages sent to the scope by altering message flow from `super` or even returning entirely different flow.  
From example above we see that `ChannelScope` adds filter to `TwitchMessage` flow which lets through only messages from given channel.

### Builder function
```kotlin
@TwitchDsl
inline fun TwitchScope.channel(channel: String, block: ChannelScope.() -> Unit) =
    ChannelScope(channel, this, coroutineContext).apply(block)
``` 
To initialize the scope we need some builder function. The example above is the most simple builder function which takes `TwitchScope` from context it's called in and creates `ChannelScope` as its child. Than applies *block* function to it. The `TwitchDsl` annotation marks the function as DSL which means that you are not able to acces *upper contexts* directly. To learn more about Kotlin DSL, look in [Kotlin documentation](https://kotlinlang.org/docs/reference/type-safe-builders.html)  
Now we can call `channel("name") { }` from any `TwitchScope`