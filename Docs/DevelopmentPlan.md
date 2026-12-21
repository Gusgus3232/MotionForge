# Development Plan

## Milestone 1 — Foundation

- Define motion-source and motion-state contracts.
- Implement time-aware sampling and history reset behavior.
- Implement velocity, acceleration, and angular-motion analysis.
- Add deterministic EditMode tests for filtering, zero delta time, and discontinuities.

## Milestone 2 — Pose pipeline and lean

- Establish a non-accumulating pose application strategy.
- Validate animation callback/update order in a minimal Humanoid test scene.
- Implement bounded lean from lateral acceleration and turning.
- Test optional/missing bone handling.

## Milestone 3 — Landing response

- Detect landing transitions from grounded state and vertical velocity.
- Drive compression and recovery from impact severity.
- Prevent false triggers on teleports and initialization.

## Milestone 4 — Integrations

- Add CharacterController and Rigidbody motion providers.
- Document a custom-provider API.
- Test root-motion and Animator update-mode interactions; document limitations honestly.

## Milestone 5 — Authoring and release quality

- Add focused inspectors, presets, diagnostics, and sample scenes.
- Write setup, tuning, API, and troubleshooting documentation.
- Validate clean import, assembly compilation, and sample behavior in the pinned Unity 6 editor version.

## Definition of done

A milestone is complete only when its behavior is implemented, tested in Unity, covered by automated tests where practical, and documented. Do not mark compatibility as supported based solely on compilation.
