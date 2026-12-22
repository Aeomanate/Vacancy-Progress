# ADR-0001: Initial platform and technology direction

- Status: Proposed; owner review required
- Date: 2026-12-22
- Replaces the initial C++20 proposal.

## Context

The application targets Windows, Android, and iOS. The owner explicitly requires C++26 and wants a product suitable for real users, with multi-compiler portability. Presentation, business logic, persistence, and platform behavior must remain independently testable.

## Proposed decision

- ISO C++26 is the required project language mode.
- Qt 6.12 LTS is the initial Qt baseline, with a documented upgrade review policy.
- Qt Quick/QML is the primary UI.
- CMake is the build system.
- SQLite is the initial local database.
- Qt SQL is the first persistence candidate, behind application-owned contracts.
- The portable core is tested with GCC, Clang, and MSVC.
- Full Qt builds use compiler/SDK combinations supported by the selected Qt release.
- CTest, Qt Test, QML tests, and a domain test framework are selected during implementation.

## C++26 portability policy

C++26 support is feature-specific and incomplete across toolchains:
- GCC uses -std=c++26 and documents implementation as experimental.
- Clang uses -std=c++2c for the working-draft mode and documents a partial feature table.
- MSVC uses /std:c++latest for implemented working-draft features; it may include experimental or not-yet-standardized functionality.

Require C++26 mode but maintain a tested portable feature subset. Use feature-test macros and compile probes. Never silently fall back to C++23 and do not use a feature in shared production code until it passes the declared compiler matrix.

## Qt/platform constraints

Qt 6.12 has a specific supported platform/toolchain matrix. A Qt-supported toolchain is not necessarily the newest compiler. Record exact Qt kits, compilers, standard libraries, Android NDK, JDK/Gradle, Xcode, SDK, and OS versions.

The portable domain/application core must compile independently of Qt. This allows broader compiler coverage even when Qt integration is tied to official kits.

## Rationale

Qt Quick provides a shared declarative UI across desktop and mobile. C++ presentation models provide a typed boundary to use cases. A portable C++ core makes compiler coverage meaningful instead of attempting unsupported Qt/compiler combinations.

Qt 6.12 LTS is a stable initial base with a longer maintenance window. C++26 remains the explicit language/learning target; feature gating protects portability.

## Consequences

Positive: modern language target; independently tested portable core; shared UI technology; isolated Qt/OS details; evidence-based toolchain claims.

Costs: C++26 support differs across compilers and standard libraries; Android/iOS SDK constraints may limit features; CI needs multiple toolchain jobs; QML and deployment need dedicated learning; SQLite is not synchronization.

## Alternatives considered

- C++23: more mature compiler support, rejected because the owner explicitly selected C++26.
- Adopt every C++26 feature immediately: rejected because it harms portability.
- Qt Widgets: mature desktop UI, not selected for shared mobile/desktop UI.
- ORM-first: deferred until relational/query needs are understood.
- Native UI per OS: rejected because it duplicates presentation and weakens the Qt learning goal.

## Revisit when

Qt support changes, a required C++26 feature is unavailable across the declared toolchains, a compiler becomes unsupported, synchronization is approved, or SQLite no longer meets measured requirements.
