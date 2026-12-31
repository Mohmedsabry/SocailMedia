# Social Media

An Android social app with posts, comments, friends and chat.

The server for posts, comments and friends is in a separate repository: [socialMedia_ktor](https://github.com/Mohmedsabry/socialMedia_ktor).

## Features

- Register and log in, with input checks
- Create, like, comment on and share posts
- Friends and friend requests
- Profile screen
- Chat over WebSocket (the chat server is not in the linked repository)

## Built with

Kotlin, Jetpack Compose, Material 3, Hilt, Coroutines and Flow, Retrofit, Ktor client (WebSocket), Coil

## Tests

Unit tests cover input validation and the register, friends and post details ViewModels. They use fake repositories.

```
./gradlew test
```

## Structure

- `data`: API calls, DTOs, mappers, repository code
- `domain`: models, repository interfaces, validation
- `presentation`: Compose screens, each with its state, events and ViewModel

## Run it

1. Start the [server](https://github.com/Mohmedsabry/socialMedia_ktor).
2. Set `API_URL` in `AuthApi.kt`, `PostApi.kt`, `ChatAPi.kt` and `ChatSocketApi.kt` to your computer's address. On an emulator, use `10.0.2.2:8080`.
3. Run the app from Android Studio. Android 8.0 (API 26) or newer.
