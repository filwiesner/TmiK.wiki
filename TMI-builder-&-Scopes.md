## IRC (Internet Relay Chat)
In the background *TmiK* communitaces with twitch using Websockets (as a *internet protocol*) and modified version of IRC (as a *language* of sorts). If you want to know more about Twitch messaging, visit their [documentation](https://dev.twitch.tv/docs/irc/guide/). For ilustration a message received from Twitch IRC may look like this: `@login=ronni;target-msg-id=abc-123-def :tmi.twitch.tv CLEARMSG #dallas :HeyGuys`
## TMI Builder (Twitch Messaging Interface)
### Scopes
TmiK uses DSL (Domain Specific Language) to make creating hierarchy of listeners easy. This hierarchy is composed using **scopes**. Each scope has the ability to transform *messages* going both down (received messages) and up (sent messages).
`MainScope` is a root scope and holds reference to client (object communicating with Twitch using IRC). `MainScope` exposes `TwitchMessage` flow where we can listen to all incoming messages, `connectionStatus` flow where IRC sends changes in internet connection and `sendRaw()` function through which we can send messages back to Twitch. We will talk about other scopes later.
> You don't have to use `MainScope`. You can create root scope of your own.

### Builder
The `MainScope` can be constructed via this builder function
```kotlin
tmi(token = "oauth:f00-8ar", username = "BotTob", secure = true, context = Dispatchers.OI) { //MainScope }
```
**token** *(requiered)* - this token identifies user that will be used to connect to Twitch IRC. You can get your token [here](https://twitchapps.com/tmi/)  
**username** *(optional - defaults to `"blank"`)* - In [documentation]() described as *"...your Twitch username (login name) in lowercase"* but it does not matter which username you will use (except one case) so this is **optional** parameter.  
**secure** *(optional - defaults to `true`)* - If true **WSS** *(**W**eb **S**ocket **S**ecure)* protocol is used. Otherwise **WS** *(unencrypted)* protocol is used.  
**context** *(optional - defaults to `Distaptchers.Default`)* - `CoroutineContext` that will be used for IRC communication and handling `Flows` of `TwitchMessages`  
**block** *(requiered)* - body of the builder where you will have access to `MainScope`  
### MainScope
In `MainScope` you will have access to all `TwitchMessage` listeners and other scopes such as `channel()` which will filter all messages inside the scope to be relevant to specified twitch channel or `user()` which will do the same but with users.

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