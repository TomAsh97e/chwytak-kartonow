# Pneumatic carton gripper for roller conveyors

[Wersja polska](README.md)

![Gripper work cycle](media/cykl_pracy.gif)

The module picks a carton of beverages off a roller conveyor: it encloses the carton from above, locks it from below and lets it be carried away. Designed in Autodesk Inventor for a company in the beverage industry.

## How it works

1. The gripper is lowered over a carton standing on the rollers.
2. A pneumatic cylinder moves the comb plate by 29 mm. Its teeth pass **between the rollers**, under the carton.
3. The carton rests on the comb, held at the sides by the jaw and a fixed stop. It can now be lifted and moved.

![Comb close-up](media/grzebien_zblizenie.gif)

## Key design features

- **Support from below.** The carton rests on steel teeth, so it does not need to be squeezed hard.
- **Roller clearance.** Ø50 mm cut-outs let the comb clear the conveyor rollers.
- **Two carton sizes.** Slots in the jaw adjust the gripper opening. Design targets: 150 × 225 × 325 mm and 185 × 265 × 365 mm.
- **Linear guidance.** The comb runs on two HGH20CA carriages, which take the load instead of the piston rod.
- **Bent sheet-metal construction**, 1.5 and 3 mm, with covers for the drive and guides.

![Exploded view](images/05_widok_rozstrzelony.png)

Exploded view: 1 frame, 2 moving comb, 3 linear guides, 4 Festo cylinder, 5 cylinder cover, 6 adjustable jaw, 7 carriage cover, 8 fixed carton stop, 9 handles, 10 valve plate.

## Specification

| | |
|---|---|
| Drive | Festo DSNU-25-30-PPV cylinder (Ø25, 30 mm stroke) |
| Stroke used | 29 mm |
| Guides | 2 × HGH20CA |
| Structure | bent sheet metal, 1.5 mm and 3 mm |
| Software | Autodesk Inventor Professional 2025 |

Full-quality videos (MP4) are in the [`media`](media) folder.

*The visuals show the 150 × 225 × 325 mm carton. The carton and conveyor are schematic. CAD files are not shared.*
