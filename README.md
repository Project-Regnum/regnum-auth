# Regnum Auth

Server-side authentication for Project Regnum on Minecraft 1.21.1, Fabric
Loader 0.20.1, Fabric API 0.116.18+1.21.1 and Java 21. Install the remapped
`regnum-auth-1.0.0.jar` and Fabric API on the server.

First-time players use `/register <password> <confirm>`. Returning players use
`/login <password>` after every connection. Until authentication, the server
blocks gameplay interactions and limits commands. Economy and Professions
consult the server's authentication state.

Back up `config/regnum-auth/accounts.json` before replacing the JAR. Accounts
are keyed by player UUID, so keep the existing server identity configuration
when updating and protect the account file like other server credentials.

Run `./gradlew build --no-daemon --console=plain` with JDK 25 for the existing
Gradle/Loom toolchain. The JAR in `build/libs` targets Java 21. The project is
distributed under the [CC0 license](LICENSE).
