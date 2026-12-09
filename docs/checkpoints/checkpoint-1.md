# Checkpoint 1 — Controller Interface

## Objective

Build and review the landscape controller interface before implementing host connectivity or platform-specific virtual game-controller output.

## Scope

- Controller screen in landscape orientation.
- Responsive layout suitable for the intended Android controller device.
- Visual states for idle, pressed, held, and released controls.
- Simultaneous touch interaction across multiple controls.
- Pointer cancellation and release handling.
- Initial interface review on Android and Windows display environments where applicable.

## Controls in scope

- Face buttons
- Directional pad
- Left and right analog sticks
- Stick-click actions
- Shoulder controls
- Trigger controls
- System/navigation controls

The final control inventory and visual arrangement must be checked against the approved reference screenshots and the project's own interaction requirements.

## Out of scope

- Connecting to a TV, PC, or another phone
- Device discovery and pairing
- Network protocol implementation
- Virtual HID/game-controller driver integration
- Bluetooth or USB controller emulation
- Custom layout editor and saved presets unless explicitly added to this checkpoint after review

## Acceptance criteria

1. The controller renders in landscape without unintended scrolling.
2. All in-scope controls are visible and correctly positioned at the agreed target aspect ratio.
3. Each digital control has a clear pressed and released state.
4. Multiple controls can be held simultaneously.
5. Stick indicators move within their allowed bounds and return to neutral on release.
6. Trigger interaction has distinct neutral and active states.
7. Releasing or cancelling a pointer cannot leave a control stuck.
8. Touch and mouse interaction can be tested in the prototype.
9. No network or host-connection functionality is represented as working.
10. The checkpoint is reviewed and explicitly approved before moving to input/connection implementation.

## Verification record

Status: **In progress**

Implementation evidence, screenshots, test results, and review notes will be added here as the checkpoint develops.

## Change control

Do not add networking, host integration, or unrelated visual customization to this checkpoint without updating the scope and acceptance criteria first.
