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

The naming of various files, packages, or any other objects must adhere to a standard naming convention (e.g., CamelCase, snake_case):

* Classes <b><u>must</u></b> be named using CamelCase, starting with an uppercase letter.
* Packages <b><u>must</u></b> be named using CamelCase, starting with a lowercase letter.
* Other files <b><u>must</u></b> be named according to the conventions used by the developers of the technology itself.

> [!TIP]
> Certain specific names may differ for the sake of convenience.

> [!NOTE]
> In some packages, names may deviate from standard naming conventions. This has not been changed for historical reasons (legacy code support).

### Package Internals

Each package can contain nested packages. Package internals cannot mix logic types; for instance, a component related to network processing cannot reside within the UI package (graphics and external interface).

Components from one package may use components from others (all connections are permitted).

## Section 1. Package Architecture

This section presents diagrams and a description of the project's package architecture. This section deals exclusively with packages.

> [!NOTE]
> In the subsequent description of the packages, they will be listed in order of priority and importance.

The following list presents an overview of internal package architectures (1).
## 1.1. Package `rf` Architecture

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

* ebanina: A package containing the application's core logic. It houses low-level components (audio player, playlist, metadata, etc.). This package contains components that utilize components from other packages;
* File: A package containing components for file system operations;
* Network: A package containing components for network operations;
* UI (User Interface): A package containing components for the graphical user interface.

## 1.1.1. Package `ebanina` Architecture

>[!WARNING]
> The name `ebanina` (which might appear somewhere in the project) doesn't mean anything.

This package contains all the necessary "scaffolding" and the components that make up the application's entire logic. You could say it is the "filling" of the application.    
The package architecture is represented by the following diagram:

```mermaid
graph TD
    ebanina --> Player
    ebanina --> Profiler
    ebanina --> KeyBindings
```

Definitions of existing packages:

* KeyBindings: A package containing everything related to hotkeys in the application;
* Player: A package containing everything related to music and audio playback;
* Profiler: A package for debugging information.

## 1.1.2. Package `ui` Architecture

This package contains all the necessary graphical components.   
The package architecture is represented by the following diagram:

```mermaid
graph TD
    ui --> editors
    ui --> t_ui
```

Definitions of existing packages:

* Editor: A package containing editor classes (see the section on editors);
* UI: A package containing the necessary classes and utility classes for working with graphics.

## 1.1.2.1 Package `info` Architecture

This package contains all the necessary graphical components for info editors.   
The package does not contain any internal packages.

## 1.1.2.2 Package `metadata` Architecture

This package contains all the necessary graphical components for metadata editors.   
The package architecture is represented by the following diagram:

```mermaid
graph TD
    metadata --> track
    metadata --> playlist
```

Definitions of existing packages:

* Track: A package containing editor classes (see the section on editors) for tracks;
* Playlist: A package containing editor classes (see the section on editors) for playlists;

## 1.1.2.3 Package `network` Architecture

This package contains all the necessary network-working components.   
The package does not contain any internal packages.

## 1.1.2.4 Package `player` Architecture

This package contains all the necessary player components.   
The package architecture is represented by the following diagram:

```mermaid
graph TD
    tabs --> audioeffects
    tabs --> audioplugins
    tabs --> automation
    tabs --> settings
```

Definitions of existing packages:

* audioeffects: A package containing components for audioeffects tab;
* audioplugins: A package containing components for audiopluginstab;
* automation: A package containing components for automation;
* settings: A package containing components for settings;

## 1.1.2.5 Package `settings` Architecture

This package contains all the necessary settings components.   
The package does not contain any internal packages.

## 1.1.2.6 Package `tags` Architecture

This package contains all the necessary tags components.   
The package does not contain any internal packages.

## 1.1.2.7 Package `tags` Architecture

This package contains all the necessary graphical components for tags editors.   
The package architecture is represented by the following diagram:

```mermaid
graph TD
    tags --> track
    tags --> playlist
```

Definitions of existing packages:

* Track: A package containing editor classes (see the section on editors) for tracks;
* Playlist: A package containing editor classes (see the section on editors) for playlists;

## 1.1.2.8 Package `statistics` Architecture

This package contains all the necessary graphical components for statistics editors.   
The package architecture is represented by the following diagram:

```mermaid
graph TD
    tags --> track
    tags --> playlist
```

Definitions of existing packages:

* Track: A package containing editor classes (see the section on editors) for tracks;
* Playlist: A package containing editor classes (see the section on editors) for playlists;