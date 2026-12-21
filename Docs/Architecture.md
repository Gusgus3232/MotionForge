# MotionForge Architecture

## Product boundary

MotionForge is a secondary-motion layer. It consumes motion data and modifies selected humanoid pose transforms while preserving the existing Animator as the source of base animation.

## Runtime pipeline

1. **Motion source** supplies world-space character motion (custom source initially; built-in adapters later).
2. **Motion sampler** maintains time-aware motion history and detects discontinuities such as teleports and respawns.
3. **Motion analysis** derives velocity, linear acceleration, and turning information with configurable filtering.
4. **Response modules** convert analyzed motion into bounded procedural offsets (lean, acceleration response, landing response).
5. **Pose application** applies offsets relative to the current animated pose at a documented point in Unity's animation evaluation cycle. The implementation must avoid accumulating offsets frame over frame.

## Design constraints

- No mandatory third-party dependencies.
- Missing optional bones must degrade safely.
- Teleports, respawns, and time-step changes must reset or reinitialize history rather than create extreme impulses.
- Every module must have independent enablement, limits, and tuning parameters.
- Root motion, Animator update modes, IK, and other animation systems require explicit compatibility tests before being advertised as supported.
- Keep the core motion-data API independent of CharacterController and Rigidbody specifics.

## Initial implementation order

Motion data contracts → sampler and analysis → pose pipeline → lean module → landing response → movement adapters → editor tooling and samples.
