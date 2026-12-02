# Nord Framework

**Shared system interfaces and service integration for NordOS.**

Nord Framework provides reusable application-facing system
interfaces for the Nord Software ecosystem.

Where Nord Toolkit provides graphical controls, rendering and
application development infrastructure, Nord Framework connects
applications and desktop components to operating-system services.

## Responsibilities

The framework provides client libraries for system capabilities
including:

- User accounts.
- System appearance.
- Audio.
- Bluetooth.
- Display configuration.
- Network management.
- Power profiles.
- Battery status.
- Time and date.

The repository also retains inherited file-management libraries,
including file operations, MIME handling, trash, volumes and
thumbnail generation.

Those file libraries have not yet been included in the native
Nord client migration.

## Architecture

Nord Framework is an application-facing integration layer.

It is not the operating-system kernel, the Nord Kernel API,
or the authority responsible for granting privileged access
to system resources.

Its long-term purpose is to provide consistent application
interfaces while delegating operating-system operations to
the appropriate Nord system services and architectural APIs.

Applications should not need to depend directly on the
implementation details of underlying platform services.

## Development status

The framework's system-service clients have been ported to
Nord Toolkit.

The December 2026 native development environment includes
a separately managed native Framework runtime and SDK.

Native and transitional Cutefish runtimes remain isolated
while the remaining desktop components complete migration.

The documented native system upgrade recorded 65 passing
Framework tests.

The current CMake package and exported client targets retain
their inherited Cutefish names.

Repository identity and internal ABI migration are separate
development responsibilities.

## Using the framework

The current native client build consumes Nord Toolkit.

Client selection and linking still use the existing
CMake package interfaces:

    find_package(CutefishClients REQUIRED COMPONENTS appearance)
    target_link_libraries(my_application PRIVATE Cutefish::AppearanceClient)

These identifiers will evolve through a deliberate migration
rather than an incompatible repository-wide rename.

## Building

Use the native NordOS development profile when developing
on NordOS:

    nord-dev --profile native

Conventional Linux development requires a matching Nord Toolkit
SDK, CMake, a C++20 compiler, ICU, PNG, PipeWire development
libraries and GoogleTest for testing.

Configure and build:

    cmake -S . -B build
    cmake --build build

Run the configured tests:

    ctest --test-dir build --output-on-failure

Install into an appropriate SDK or staged development prefix
rather than replacing unrelated system libraries.

## Roadmap

- Complete native service-client migration.
- Establish Nord-owned library and package identities.
- Migrate or replace inherited file-management libraries.
- Strengthen integration with Nord architectural APIs.
- Reduce direct dependence on platform-specific services.
- Establish stable, documented application-facing contracts.

## Related projects

- [NordOS](https://github.com/serjykalstryke/NordOS)
- [Nord Toolkit](https://github.com/serjykalstryke/NordToolkit)
- [Nord Settings](https://github.com/serjykalstryke/NordSettings)
- [Nord Files](https://github.com/serjykalstryke/NordFiles)

## History and license

Nord Framework originated from
[Cutefish Framework](https://github.com/cutefishos/cutefish-framework).

BSD-3-Clause. See [LICENSE](LICENSE).

Original copyright and attribution notices remain applicable.
