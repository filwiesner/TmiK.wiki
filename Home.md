## Twitch messaging in Kotlin - TmiK

### Introduction
TmiK is multiplatfrom Twitch messaging library written in Kotlin. Create **simple** and easy to read hierarchy of **filters** and **listeners**. You can start with just few lines of code:
```kotlin
tmi("oauth:$myToken") {
  onConnected { join("my_channel") }
  onMessage { 
    // Respond to channel from where the message came
    sendMessage("Nice to see you @${message.displayName} !") 
  }
}
```
  
### Dependencies
TmiK relies only on: 
- [KotlinX **Coroutines**](https://kotlinlang.org/docs/reference/coroutines-overview.html)
- [OkHttp](https://square.github.io/okhttp/) for JVM implementation of WebSockets
- [ws](https://www.npmjs.com/package/ws) for JS implementation of WebSockets

## Installation
You can download this library from bintray
```groovy
repositories {
    maven { url "https://dl.bintray.com/wooodenleg/maven" }
}

dependencies {
    implementation "com.tmik:TmiK-jvm:$tmikVersion" // For JVM
    // OR
    implementation "com.tmik:TmiK-js:$tmikVersion" // For JS
}
```

