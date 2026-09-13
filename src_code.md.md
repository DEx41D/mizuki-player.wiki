# Source code

This chapter focuses on the project's source code. 
Key information including more low-level details can be found in the Javadocs.

## Structure of source code

### Introduction

The core source code structure is built around key packages that house components responsible for specific functions. Thus, the `network` package logically contains everything related to networking, while the `file` package holds everything related to the file system.

Some packages may have ambiguous or unusual names (such as `Iligal`). This approach often stems from specific conceptual or implementation choices, though it is frequently simply a result of the authors' lack of imagination.

### Class and Package Naming

It is standard practice to name classes based on their purpose or their functional role.
For classes that do not represent entities intended to be used in collections, it is common practice to add a suffix (such as Controller, Service, Component, or Processor) to the name.

For instance, a class named `Track` would logically represent an actual track (whether on a network or a local disk), whereas a class named `TrackController` would logically represent an entity that manages `Track` objects.

Manager classes (such as `Controller`) are also typically named according to their specific purpose. It is important to understand the distinctions between these names:

- **Controller:** Something that manages the objects themselves without involving low-level operations.
- **Service:** Something that acts as a utility or helper class.
- **Processor:** Similar to a `Controller`, but authorized to handle low-level logic.

### Package Internals

Each package can contain nested packages. Package internals cannot mix logic types; for instance, a component related to network processing cannot reside within the UI package (graphics and external interface).

Components from one package may use components from others (all connections are permitted).

## Package `rf` Architecture

This is the root package containing all the application components.    
The package architecture is represented by the following diagram:

```mermaid
graph TD
    rf --> ebanina
    rf --> UI
    rf --> File
    rf --> Network
    rf --> clukva
```

> [!NOTE]
> The project includes a `util` package. This package was spun off into a separate module and subsequently became the independent project [clukva](https://github.com/Rediska4445/clukva).

Definitions of existing packages:

* ebanina: A package containing the application's core logic. It houses low-level components (audio player, playlist, metadata, etc.). This package contains components that utilize components from other packages.
* File: A package containing components for file system operations.
* Network: A package containing components for network operations.
* UI (User Interface): A package containing components for the graphical user interface.

## Package `ebanina` Architecture

This package contains all the necessary "scaffolding" and the components that make up the application's entire logic. You could say it is the "filling" of the application.    
The package architecture is represented by the following diagram:

```mermaid
graph TD
    ebanina --> Player
    ebanina --> Profiler
    ebanina --> KeyBindings
```

Definitions of existing packages:

* KeyBindings: A package containing everything related to hotkeys in the application.
* Player: A package containing everything related to music and audio playback.
* Profiler: A package for debugging information.
