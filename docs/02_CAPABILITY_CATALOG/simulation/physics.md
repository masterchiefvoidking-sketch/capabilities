# Physics

## Name

Physics

## Purpose

Compute physical interactions including collision detection, rigid body dynamics, and constraint solving.

## Consumes

Configuration, Simulation (as runtime context)

## Produces

Updated physical state (positions, velocities, forces)

## Inputs

Body definitions, forces, constraints, time delta, collision shapes

## Outputs

Updated positions and velocities, collision events, force vectors

## Dependencies

### Capability Dependencies

Configuration

### External Dependencies

Physics engines (Box2D, Bullet, PhysX)

## Consumers

Simulation, Game Logic

## Owner

`simulation-platform`

## Qualification

Energy conservation within documented tolerance; collision detection accuracy; stable stacking verified

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Tunneling at high velocity — documented limits; constraint overload — degrade gracefully; NaN propagation — detect and halt

## Replacement Strategy

none

## Explicit Non-Goals

Fluid dynamics (unless extended via ADR), soft body simulation, particle effects rendering, network physics sync
