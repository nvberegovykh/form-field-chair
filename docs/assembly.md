# Assembly concept

This is a sequence for a benchtop prototype, not a construction-ready drawing. Dimensions, fasteners, materials, load ratings, tolerances, and wiring remain to be engineered and verified. Do not sit on a printed shell or rail until a qualified engineer has rated and tested the complete assembly.

## Stack-up

```text
        [A] removable sensor pods: left / crown / right / lower rail
                  ┌──── adjustable arc carrier ────┐
                  │ [B] X-axis reflector carriage  │
                  └────────────────────────────────┘
                          seated envelope
                 [C] gyroid shell + padded panels
                  [D] seat pan / back subframe
                     [E] rated chair base
          [F] isolated electronics enclosure + cable chain
```

## Proposed sequence

1. **Human factors mockup:** build a full-scale cardboard/plywood envelope to check seat entry/exit, line of sight, adjustability, reach, and accessibility before installing electronics.
2. **Rated chair core:** select a commercially load-rated chair base and seat/back support. Keep the sensing assembly mechanically separate; obtain engineering review before any modification.
3. **Shell coupons:** print small gyroid/lattice coupons and larger segmented panels. Evaluate print orientation, creep, cleaning, skin contact, snag hazards, and fastener pull-out. The generated render is aesthetic reference only.
4. **Rail fixture:** fabricate a guarded aluminum extrusion or CNC plate arc with adjustable, positively locked mounts. Provide a manual release and hard stops.
5. **Reflector stage:** mount a low-speed, guarded linear slide with limit switches and a manual override. First use a calibration target; no person in the motion envelope during characterization.
6. **Sensor pods:** use keyed removable enclosures, strain-relieved low-voltage connectors, and an inventory label. Test each module on a bench, independently.
7. **Edge enclosure:** mount power conversion and compute in a ventilated, isolated enclosure away from pinch zones. Use fused supply, cable management, and a hardware power-off switch.
8. **Integration review:** document assembly torque, cable paths, cleaning, pinch points, stability, electromagnetic/optical exposure, and fault response before any supervised human factors study.

## Fabrication split

- **FDM / large-format printing:** shell segments, non-load-bearing sensor housings, cable guides, alignment jigs.
- **CNC router / mill:** rail plates, reflector brackets, seat interface fixtures, calibration-target holders.
- **Off-the-shelf:** rated chair base, linear guide, bearings, fasteners, power supply, compute, sensors, emergency stop.
- **Upholstery shop:** removable cleanable cushion covers and contact surfaces.

## Drawing package still required

Parametric CAD with revision history; fully dimensioned orthographic drawings; exploded view; fastener schedule; tolerance stack; wiring diagram; cable/connector table; sensor field-of-view drawings; structural calculations; risk analysis; assembly inspection checklist. CAD should be added under `hardware/cad/` only after it is clearly marked prototype and load ratings are independently addressed.