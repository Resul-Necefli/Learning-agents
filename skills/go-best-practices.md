# Go Best Practices

## Architecture Rules
- Business logic must be decoupled from HTTP handlers.
- The Repository layer must handle database operations.
- The Service layer must encapsulate the business logic.

## Code Style
- Write small, focused functions.
- Avoid generic packages like “utils” and “helper”.
- Readability takes precedence over optimization.

## Interfaces
- Define interfaces where they are consumed (consumer-driven).
- Avoid bloated interfaces (keep them small and single-purpose).

## Error Handling
- Every error must be handled explicitly.
- Errors should be wrapped with context.

## Concurrency
- Always design with race conditions in mind when using goroutines.
- Shared state must be minimized.

## Maintainability
- Code must be open for future changes (extensible).
- Simplicity is always the priority.
