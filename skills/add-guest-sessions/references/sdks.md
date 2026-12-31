# Official AnonSession SDKs

All 13 SDKs live in https://github.com/bytewaveco/anonsession-sdk and share the same wire protocol, local zero-hop JWKS verifier (`ES256`, `RS256`, `ML-DSA-44`, `ML-DSA-65`), automatic PoW solver, PKCE handoffs, and HMAC-SHA256 webhook verification.

| Language | Install | Server entry point |
| :--- | :--- | :--- |
| **TypeScript / JS** | `npm install anonsession` | `createAnonSession` from `anonsession/server` · `createAnonSessionClient` from `anonsession/client` |
| **Python** | `pip install anonsession` | `create_async_anon_session` / `create_anon_session` from `anonsession` |
| **Rust** | `cargo add anonsession http@1` | `anonsession::AnonSessionServer` |
| **Go** | `go get github.com/bytewaveco/anonsession-sdk/sdks/go` | `anonsession.NewServer` |
| **Ruby** | `gem install anonsession` | `AnonSession::Server.new` |
| **Java** | `com.anonsession:anonsession:0.3.2` (Maven Central) | `AnonSessionServer.builder(projectId, secretKey)` |
| **Kotlin** | `com.anonsession:anonsession-kotlin:0.3.2` (Maven Central) | `AnonSessionServer(ServerOptions(...))` |
| **C# / .NET** | `dotnet add package AnonSession` | `new AnonSessionServer(new AnonSessionServerOptions { ... })` |
| **PHP** | `composer require anonsession/anonsession` | `new AnonSession\AnonSessionServer(...)` |
| **Swift** | SPM `https://github.com/bytewaveco/anonsession-sdk-swift.git` | `AnonSessionServer(options: ...)` |
| **Elixir** | `{:anonsession, "~> 0.3.2"}` (Hex.pm) | `{AnonSession.Server, ...}` in supervision tree |
| **Dart / Flutter** | `dart pub add anonsession` | `AnonSessionServer` (`package:anonsession/server.dart`) |
| **C++20** | CMake FetchContent `sdks/cpp/v0.3.2` | `anonsession::AnonSessionServer` |

For full copy-pasteable code per language, call the `get_integration_guide` MCP tool with the language slug (`python`, `rust`, `go`, `ruby`, `java`, `kotlin`, `dotnet`, `php`, `swift`, `elixir`, `dart`, `cpp`) or read `https://anonsession.com/llms-full.txt`.
