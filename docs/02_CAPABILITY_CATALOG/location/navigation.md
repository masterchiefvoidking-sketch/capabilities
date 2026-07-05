# Navigation

## Name

Navigation

## Purpose

Compute routes and provide turn-by-turn guidance between geographic locations.

## Consumes

Maps, Geolocation, Configuration

## Produces

Route plans, turn-by-turn instructions, ETA estimates

## Inputs

Origin and destination (coordinates or addresses), transport mode, route preferences (fastest, scenic, avoid tolls)

## Outputs

Route geometry, step-by-step instructions, distance and duration estimates

## Dependencies

### Capability Dependencies

Maps, Geolocation, Configuration

### External Dependencies

Routing engines (OSRM, Valhalla, Google Directions)

## Consumers

Maps, Notifications, Calendar (for travel time)

## Owner

`location-platform`

## Qualification

Route accuracy verified against reference routes; rerouting on deviation; offline route data support documented

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

No route found — report with reason; GPS unavailable — request manual input; road closure — reroute if data available

## Replacement Strategy

none

## Explicit Non-Goals

Map tile rendering (see Maps), fleet management, real-time traffic prediction, indoor navigation (unless extended via ADR)
