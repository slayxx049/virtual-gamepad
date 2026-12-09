# Project Architecture

## Purpose

Define an extensible architecture for a virtual gamepad whose controller interface is independent of the mechanism used to deliver input to a host device.

This document describes the design of this project. It does not specify compatibility with any third-party receiver or proprietary controller protocol.

## Design principles

1. **Separation of concerns:** visual controls must not depend directly on a particular host platform.
2. **One controller state:** all active buttons, directional inputs, sticks, and triggers are represented in a consistent state model.
3. **Explicit platform adapters:** operating-system-specific functionality belongs behind platform interfaces.
4. **Transport independence:** input state is separated from the network or local transport used to deliver it.
5. **Testability:** input transitions and state serialization should be testable without a connected host.
6. **Original implementation:** project code, graphics, names, and communication formats are developed for this repository.

## Logical components

### 1. Controller UI

Responsible for rendering the controller and reporting user interactions.

Initial controls planned:
- Face buttons
- Directional pad
- Left and right analog sticks
- Stick-click actions
- Left and right shoulder controls
- Left and right triggers
- System/navigation controls

The UI reports normalized input changes. It does not implement network communication.

### 2. Input state engine

Maintains the current controller state:
- Digital button states
- Normalized stick axes
- Trigger values
- Pointer ownership for simultaneous touch input

It also handles press, release, cancellation, and focus-loss transitions so controls do not remain logically pressed after an interrupted interaction.

### 3. Connection manager

Owns connection lifecycle and user-visible status:
- Disconnected
- Discovering
- Pairing
- Connected
- Reconnecting
- Error

Discovery and pairing mechanisms will be specified separately. No third-party device service identifiers or proprietary message formats are part of this design.

### 4. Transport layer

Moves project-defined controller state between the controller and a host receiver.

The protocol is not yet specified. Before implementation, it needs a written contract covering message framing, state representation, sequencing, heartbeat, disconnect behaviour, and authentication.

### 5. Host adapters

Provide platform-specific integration behind a common interface. Planned targets are Windows, Android-to-device scenarios, and browser environments. Their capabilities and constraints will be assessed independently rather than assumed to be identical.

## Proposed source layout

```text
src/
  controls/       # Reusable visual controls
  input/          # Controller state and input transitions
  connection/     # Connection lifecycle and discovery interfaces
  transport/      # Project-owned transport contract and implementation
  layouts/        # Controller layout definitions
  platform/       # Platform-specific adapters
  utils/          # Shared utilities
tests/
docs/
  architecture.md
  checkpoints/
```

The repository may evolve this layout as the implementation language and platform strategy are finalized.

## Data model direction

The input engine should expose one controller-state snapshot rather than requiring each visual control to know how the host receives input.

The initial model will represent:
- A set of pressed digital controls
- Left and right stick axes in a documented normalized range
- Left and right trigger values in a documented normalized range
- A monotonically increasing state revision or sequence value where required by the eventual transport

Exact axis conventions, dead zones, trigger ranges, and update frequency remain implementation decisions and must be documented and tested before transport work begins.

## Security and reliability requirements

Before enabling remote connections:
- Pair the controller with an explicitly selected host.
- Authenticate the session.
- Protect input traffic against unauthorized access and tampering.
- Validate incoming messages and reject malformed data.
- Handle connection loss and stale input state safely.
- Do not connect to unknown devices automatically.

## Decisions not yet finalized

- Primary implementation framework for the production app
- Host receiver implementation for each platform
- Discovery mechanism
- Transport protocol and message schema
- Pairing and session authentication design
- Analog calibration and input update policy

These decisions are intentionally deferred until the interface checkpoint is reviewed and approved.
