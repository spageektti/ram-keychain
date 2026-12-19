
# RAM Keychain

A 3D-printable case that turns an old DDR2 RAM module
into a keychain without modifying the original PCB.

![Finished keychain](images/finished.jpg)

## Compatibility

Designed and tested with the Samsung M378T2953EZ3-CE6:

- Capacity: 1 GB
- Type: DDR2-667
- PCB dimensions: 133.35 x 30 mm
- PCB thickness: 1.27 mm

Compatibility with other RAM modules has not been tested.

## Files

- [FreeCAD source](cad/ram-keychain.FCStd)
- [Back frame](stl/back.stl)
- [Front frame](stl/front.stl)

## Printing

The original prototype was printed on a Prusa MINI+
using Prusament PLA Galaxy Black.

| Setting | Value |
    |---|---|
    | Layer height | 0.15 mm |
    | Perimeters | 4 |
    | Infill | 25% Gyroid |
    | Supports | None |
    | Brim | 3 mm |
    
    Estimated filament consumption: 8.43 g.

Estimated printing time: 36 minutes.

## Assembly

![Components](images/components.jpg)

1. Place the RAM module inside the back frame.
2. Align the front frame with the four pins.
3. Press the two halves together gently.
4. Attach a keyring.

The original prototype holds together without glue.
Fit may vary depending on printer tolerances.

## License

Copyright (c) 2026 spageektti

The CAD and STL design files are licensed under the
CERN Open Hardware Licence Version 2 - Permissive
(CERN-OHL-P-2.0).

See [LICENSE](LICENSE) for details.
