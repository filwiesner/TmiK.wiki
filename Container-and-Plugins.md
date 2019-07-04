## Container
Container is `TwitchScope` that (additionally to TwitchScopes) provides `IrcState` (Connection status), `connect` and `disconnect` functions and ability to add Plugins relevant to that container. Containers can be perceived as closed environment where all events go through plugins that can alter (or filter) them. 
> `MainScope` is Container. That's why you can add plugins in its context without declaring container on your own.  

*TmiK* provides basic builder function `container`. Container relies on `MainScope` (or other `TmiStateProvider`) so it's must be called only inside its context.

## Plugins
Plugins provide an easy *plug&play* functionality to your code. They may be similar to `TwitchScope` because they can filter or map incoming and outgoing messages but Plugins don't have body (context). For example *TmiK* provides `Reconnect` plugin that observes connection states and tries to reconnect (and rejoin channels) when you go offline. Or imagine *Greeter plugin* that observers all incoming messages and if it sees new user it sends *welcome message*  
All incoming and outgoing messages goes through all plugins and each plugin can filter out or alter each message. In addition to that plugins can send messages or connect/disconnect to/from Twitch