# MotionForge

Procedural secondary-motion toolkit for Unity Humanoid characters.

MotionForge adds a configurable procedural motion layer on top of existing Animator-driven animation. It is designed to complement authored animation rather than replace character controllers, Animator Controllers, or animation clips.

## Status

Early development. APIs and supported integrations are not yet stable.

## Initial scope

- Motion input abstraction for custom, CharacterController, and Rigidbody-driven characters.
- Motion analysis: velocity, acceleration, and turning.
- Procedural lean and acceleration/deceleration response.
- Landing compression and recovery.
- Non-destructive pose application with explicit animation update-order handling.

## Requirements

- Unity 6 (exact minimum editor revision to be pinned after local validation).
- Humanoid Animator rig for the initial implementation.

## Development

See [Architecture](Docs/Architecture.md) and [Development Plan](Docs/DevelopmentPlan.md).
