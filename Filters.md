## Basic filters
**TmiK** provides few basich filters which will **filter** incoming **messages** in given **scope**.
### Channel
The first scope you will probably use is `ChannelScope`. It's used to encapsulate logic for given Twitch channel. You can use the default builder inside any *scope* like this:  
```kotlin
channel("MyAwesomeChannel") {
  // Now we are inside ChannelScope
  // We can use 'chanel' property to access name of channel in this context
}
```
Inside `ChannelScope` you will only get messages that have something to do with this channel (that means that you won't be able to listen to some messages).  
In addition to filtering you will be able to use helper functions that are specific for `ChannelScope`. For example when you `sendMessage()` you don't have to specify the channel. You can just send the message (like this `sendMessage("message")`) and the chanel will be inserted based on current context.
### User
`UserScope` is basically the same as `ChannelScope` but for users. You can use the default builder inside any *scope* like this:  
```kotlin
user("SomeFriend") {
  // Now we are inside UserScope
  // We can use 'user' property to access username of user in this context
}
```  
Inside `UserScope` you will only get messages that have something to do with this user. You will also have access to helper methods like `timeout()` that will timeout user in context without need to specify the username (you will still have to specify the channel)  
> Due to nature of Kotlin **DSL builders** you don't have a direct access to upper scopes. This means that if you have hierarchy like this:  
> ```kotlin
>channel("channelname") { 
>   user("username") { 
>     // X 
>   } 
>}
>```  
>you won't be able (at 'X') to access `channel` property of `ChannelScope` directly. You will have to call `this@channel.channel`.  
## Custom filters
**TmiK** also provides two ways to create *filters* with your own predicate. `FilterScope` and `FilterUserStateScope`.
### Filter scope
`FilterScope` is just thin wrapper with one predicate that you can set with `withPredicate()`. `FilterScope` will filter incoming messages according to your predicate. For every incoming message `withPredicate()` will be called passing in the `TwitchMessage` and based on return it will filter that message (false to skip, true to let be). 
```kotlin
filter { 
  // Basic implementation of ChannelScope that will let through only messages from channel "mine"
  withPredicate { it.rawMessage.channel == "mine" }
  
  // Place for listeners or other scopes
}
```

### Filter user state scope
This scope works jut like normal filter with one exception. From start it lets through only messages that are tied to `UserState` (messages that implement `UserStateRelated` interface - `UserStateMessage`, `TextMessage` and `UserNoticeMessage`). That means that you can filter based directly on user information.
```kotlin
filterUserState {
  // Lets through only messages from users that are not moderator
  withPredicate { !it.isMod }
  
  // Place for listeners or other scopes (listeners only for UserStateRelated listeners)
}
```