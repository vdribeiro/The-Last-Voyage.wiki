This is a **Kotlin Multiplatform** project following **Clean Architecture**. 
Its design ensures that the business logic remains platform-agnostic with a strict Unidirectional Dependency Flow.

## Package Responsibilities

### core
Utilities that are agnostic of the business logic and should never depend on any other package.
* **audio**: Audio Player implementation.
* **flow**: Coroutine dispatchers.
* **locale**: Localization and date/time formatting.
* **network**: Network observers.
* **platform**: OS-specific APIs.
* **resource**: Resource index.
* **security**: Encryption, hashing, and UUID utilities.
* **telemetry**: Logging and crash reporting.

### data
Responsible for data persistence and retrieval.
* **config**: User preferences and configurations.
* **database**: SQLDelight implementations and drivers.
* **http**: Ktor client configuration and network logic.
* **serializer**: JSON parsing and serialization.
* **storage**: File system access.

### domain
Business rules and entities.
* **cheats**: Easter eggs and secret command handling.
* **command**: Command-bus pattern for decoupled communication.
* **flag**: Feature flags.
* **usecase**: Implementation of specific business workflows.

### ui
What the user interacts with.
* **lifecycle**: Platform-aware lifecycle observers.
* **navigation**: Routing logic and navigation graph definitions.
* **screen**: UI Composables and State management.
* **theme**: Design system.

### test
Test utilities like annotations and fake data.

## Testing Strategy
The testing structure mirrors the source code to ensure 1:1 coverage.