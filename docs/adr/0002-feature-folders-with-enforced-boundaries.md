# Server features are folders with compiler-enforced boundaries

The server is organized by feature, as Django organizes apps. Each feature is a folder with fixed file roles (`routes.rs`, `handlers.rs`, `serializers.rs`, `models.rs`, `services.rs`, `admin.rs`). Rust visibility keeps everything private except `models` and `services`, so one feature cannot call another feature's handlers. Each table has one owning feature, and only the owner writes it. We chose this because the earlier layout had no rule: routers were declared in four different styles, one `models.rs` mixed database rows with API types for every social feature, and files reached 2,700 lines because features called each other's private helpers. The rules are in `docs/CODING_STANDARDS.md`.

## Considered Options

- **Full DDD layering** (domain, application, and infrastructure layers, repositories, entities separate from Diesel rows). Rejected because most of the server is CRUD for a messenger. The ceremony would roughly double the files and add little. Feature folders with a public `services.rs` keep the useful parts: clear boundaries and module names from `GLOSSARY.md`.
- **A Cargo workspace with one crate per context.** Rejected for now, because at about 20,000 lines it is not worth the build and dependency overhead. With the boundaries in place, a later split is mechanical.
- **An injected permission-checker trait.** Rejected because permissions have one implementation. Instead, `CurrentUser` and `AdminUser` can only be built by `auth`, so a service that takes one has compile-time proof that authentication ran, and it checks its own permissions. A trait is added only when a second real implementation exists, as with `ObjectStorage` and `RoomRepository`.

## Consequences

- `sfu/` and `signaling/` keep their own layout. They are real-time infrastructure without REST resources.
- Diesel's `schema.rs` stays global, so table ownership is enforced by review, not by the compiler.
- `tests/feature_layout.rs` fails the build when a feature's `mod.rs` breaks the visibility template. Without it, a single `pub mod handlers;` would quietly remove a boundary.
- URLs stayed the same through the restructure. The API redesign is a separate change, described in `docs/API_DESIGN.md`.
