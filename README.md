# Virtual Gamepad

A cross-platform virtual gamepad project focused on a responsive on-screen controller and a separately designed host connection layer.

## Project direction

The project is being developed in checkpoints. The first milestone focuses on the controller interface and its interaction states. Input processing, host connectivity, and platform-specific integration will follow only after the relevant requirements are specified and tested.

## Planned platforms

- Android
- Windows
- Web/browser environments

Platform support will be introduced in stages. The exact capabilities of each platform will be documented as they are implemented and verified.

## Current status

**Checkpoint 1 — Controller interface:** specification and visual implementation in progress.

No host connectivity or virtual game-controller output is claimed at this stage.

## Development principles

- Original implementation and project-owned visual assets.
- Clear separation between interface, input state, transport, and platform integration.
- Explicitly document verified behaviour; mark assumptions as unverified.
- Build and review one checkpoint at a time.

## Documentation

- [Architecture](docs/architecture.md)
- [Checkpoint 1: Controller Interface](docs/checkpoints/checkpoint-1.md)
