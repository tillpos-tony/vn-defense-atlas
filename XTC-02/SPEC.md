# XTC-02 4x4 amphibious APC display model

External-appearance model made from public sources. Units are metres, Z up.
Front = +X, vehicle left = +Y, ground z = 0, x = 0 at mid-length. The white `XTC-02`
lettering on the bow wave deflector, a simplified unit badge, two large flat windscreens,
a roof remote weapon station with two machine guns, and the twin stern waterjets are modelled.

## Files

| File | Content |
|---|---|
| `xtc_02.sculta` | Whole vehicle: hull, 4 wheels, cab glazing, hatches, RCWS, waterjets, fittings and markings |
| `preview.png` | Quad view |
| `print/xtc_02.stl`, `.3mf` | 1:35, millimetres (see Print notes) |
| `vfx/xtc_02.glb`, `.usdz` | Full scale, metres, with materials |
| `export.conf` | Print scale and preview model for `scripts/export.sh` |

## 1. Published

Technical figures were released at the National Achievements Exhibition in Hanoi in
September 2025 and reported by Thanh Niên [1], Vietnam.vn [2], Báo Pháp Luật [3] and
Người Lao Động [4]. Wikipedia [5, 6] and the 2025 Russian review [7] add layout details.

| Item | Value | Used in model |
|---|---|---|
| Overall length x width x height | 7.185 x 2.760 x 2.225 m [1, 2, 4] | yes (hull length, width; see section 4) |
| Ground clearance | 400 mm [1, 2, 4] | yes (hull underside z = 0.40) |
| Combat mass | 12.7 t [1, 2, 3, 4] | no |
| Crew / troops | 3 + 9 [1, 2, 4] | no (no interior) |
| Wheel formula | 4x4, independent suspension [5, 6, 8, 13] | yes (2 axles, 4 wheels) |
| Engine position | front / bonnet layout [5, 7] | yes (long bow, no rear engine deck) |
| Amphibious propulsion | twin stern waterjets and a bow wave deflector [5, 6, 7] | yes |
| Max road / water speed | 95 km/h / 12 km/h forward [1, 2, 4] | no |
| Range | 800 km [1, 2, 4] | no |
| Main armament | 12.7 mm NSV HMG on a remote weapon station [1, 3, 5, 6] | yes |
| Secondary armament | coaxial 7.62 mm PKT [1, 3, 5, 6] | yes |
| Weapon station | self-stabilising, -13 to +65 degrees, 360 degrees, 8 smoke grenade launchers, day/night electro-optical sight [1, 5, 6, 7] | yes (two guns, cradle, 8 launchers, sight head) |
| Protection | welded steel hull stops 7.62 x 39 mm steel-core; armoured glass stops 7.62 x 54 mm alloy-core [1, 3, 4, 7] | no (external shape only; glazing is dark) |
| Obstacle performance | 31 degree gradient, 25 degree side slope, 0.8 m trench, 0.4 m step [1, 2, 4] | no |
| Doors | two front side doors for driver/commander, one stern troop door, roof hatches [5, 6, 7] | yes (outlines only) |
| Electronics | NBC detection, laser warning receiver, automatic fire suppression, VRU-812S radio, multispectral mast [1, 5, 6] | partly (exhaust/mast, antennas, launcher tubes) |
| Transmission | mechanical, 9 forward / 1 reverse [1, 5, 6] | no |

## 2. Read from photographs (approximate; no camera solve)

The 2025 exhibition photographs in sources [1, 2, 3, 4, 7, 9, 10, 11] show a long,
boat-shaped bow, a broad upright wave deflector with white `XTC-02` lettering, a slatted
folded trim vane, two large sloped windscreens with wipers, a tall flat-sided troop
compartment, large single wheels at each corner, a U-shaped roof weapon station, two
whip antennas and a capped exhaust/sensor stack at the rear. The 2022 leaked prototype
[8] had a higher, more pronounced V-hull and no visible weapon station; this model
follows the 2025 production appearance.

No photogrammetric solve was run for this first revision. Station coordinates below are
read from the side and three-quarter views and are about +/- 0.2 m; smaller parts are worse.

| Item | Value (m) |
|---|---|
| Axle x positions (front, rear) | 1.98, -1.62 (3.60 m wheelbase) |
| Tyre outside radius / centre y | 0.545 / +/- 1.16 |
| Hull roof | 1.98 |
| Hull width over the shoulder (y) | +/- 1.38 |
| Bow wave deflector | trapezoidal, y +/- 1.06 at z 1.31 tapering to +/- 0.86 at z 0.86 |
| Windscreens | from (x 2.80, z 1.56) to (x 2.20, z 1.94); about 58 degrees from horizontal |
| Side door window, each side | x 1.01 to 1.59, z 1.53 to 1.83 |
| Stern waterjet centres | x -3.42, y +/- 0.86, z 0.76 |
| Roof weapon station centre | x -0.40 |

### Checks

- The asserts at the end of `xtc_02.sculta` hold the hull length (7.185 m), hull width
  (2.760 m) and hull height (1.58 m, from z 0.40 to z 1.98).
- The exported print mesh was checked with `sculta inspect`: `WT=ok NM=0 B=0`, 12 loose shells.
- The model is 7.40 x 3.20 x 2.90 m overall with mirrors, antennas, waterjets and the
  elevated guns; the 7.185 m hull excludes those fittings (compare the XTC-03 note [12]).

## 3. Estimated or invented

- **Published height.** The 2.225 m figure is read as the vehicle with the weapon
  station stowed and without antennas. Hull roof z = 1.98 m is estimated; the display
  pose here (guns at about 9 degrees, antennas raised) reaches 2.90 m. No source gives
  a roof height or a stowed weapon-station height.
- Belly, V-hull and keel cross-section: mostly hidden behind the wheels.
- Wheel size, wheelbase, axle positions, tyre tread and fender geometry.
- Windscreen angle, door outlines, side firing ports, handrails and their positions.
- Stern face, stern troop door and waterjet nozzle detail: seen only obliquely [4, 7].
- Roof hatch layout, the two hatch pairs and the deck band.
- RCWS geometry: the U-shaped cradle, gun receivers, sight head and launcher angles are
  simplified from close-ups [9, 10, 11]; the guns are drawn at about 9 degrees elevation.
- Number, height and position of whip antennas, and the capped rear stack.
- **Finish and markings.** Photographs show both plain dark olive and parade camouflage.
  This model uses plain olive with a darker upper deck. No camouflage pattern is modelled.
  The bow lettering uses a standard font, the unit badge is a simple red/yellow disc;
  neither is copied artwork.

## 4. Conflicts with published figures

- **Height.** 2.225 m [1, 2, 4, 5, 6] vs 2.255 m [3 and its reprints] vs "about 2.2 m" [7]
  and the rounded 7.2 x 2.7 x 2.2 m in the Janes A80 report [13]. The 30 mm spread
  does not change the visible shape; the model does not resolve which is right.
- **Length.** 7.185 m [1, 2, 3, 4, 5, 6] vs 7.2 m [7, 13] and 7.4 m in VIDEX 2026
  coverage [14]. The model uses 7.185 m for the bare hull; with the bow label and the
  waterjet nozzles the exported assembly measures 7.40 m.
- **Mass.** 12.7 t [1, 2, 3, 4, 5, 6, 15] vs a rumoured 13.6 t per vehicle in a VIDEX 2026
  report [14]. Not used.
- **Troops carried.** 9 [1, 2, 3, 4, 5, 6] vs "seats for eight paratroopers" [7]. Not used.
- **Water speed.** 12 km/h [1, 2, 4, 5, 6, 13] vs 10-12 km/h [7]. The 11.5 kph swimming
  speed in VIDEX 2026 coverage [14] belongs to the T-1 light tank, not the XTC-02, though
  it is repeated alongside XTC-02 coverage. Not used.
- **Weapon elevation.** -13 to +65 degrees [1, 2, 5] vs -12 to +65 degrees [3].
- **Designation.** "Xe thiết giáp chở quân" (armoured personnel carrier) [5, 6] vs
  "Xe Tác Chiến" (combat vehicle) [7]. The external shape is unaffected.
- **Protection level.** "STANAG 4569 Level 3" is asserted by Wikipedia [5, 6]; the
  primary reports give calibre-based protection only [1, 3, 4]. Not used.
- **Development.** First public appearance as a leaked, unarmed high-clearance prototype
  in 2022 [8]; official figures and the RCWS-equipped vehicle only from 2025 [1].
  The model uses the 2025 configuration.

## 5. Known differences from the photographs

- Plain olive paint; no camouflage pattern.
- Unit badge is a simplified disc, not the printed crest and number plates.
- Suspension arms, underbody, tow fittings and interior are reduced or absent.
- Small text on the number plates is not reproduced.
- Left-side positions assume mirror symmetry with the photographed right side.
- A clear side elevation, a rear elevation and a top view would help most.

## Print notes

Files in `print/` are 1:35, in millimetres, one colour, with z = 0 at the ground. They are **not print-ready**.

| Model | Size x, y, z (mm) | STL triangles |
|---|---|---|
| `xtc_02` | 211.1 x 91.4 x 82.9 | 17,936 |

- One union body, checked with `sculta inspect`: `WT=ok`, `NM=0`, 12 loose shells.
- Camouflage and markings (parts named `paint_*`) are left out of the print files.
- The union shifts some vertices to resolve coplanar faces; it can move them by up to
  about 1 mm at full scale (0.03 mm at 1:35).
- The mirrors reach 3.20 m (91.4 mm at 1:35), well beyond the published 2.760 m hull width.
- Antennas, mirror stalks, wiper arms, smoke launchers and gun barrels are too thin
  to print reliably at 1:35.

## Sources

Sources 1 to 15 accessed 2026-12-29.

1. https://thanhnien.vn/hinh-anh-thiet-giap-cho-quan-xtc-02-do-viet-nam-san-xuat-lan-dau-cong-bo-185250901093710283.htm (Thanh Niên, 1 Sep 2025; figures released at the National Achievements Exhibition)
2. https://www.vietnam.vn/en/hinh-anh-thiet-giap-cho-quan-xtc-02-do-viet-nam-san-xuat-lan-dau-cong-bo (Vietnam.vn, English translation of source 1)
3. https://baophapluat.vn/kham-pha-chien-ma-thep-xtc-02-do-viet-nam-tu-nghien-cuu-che-tao-san-xuat.html (Báo Pháp Luật Việt Nam, 6 Sep 2025)
4. https://nld.com.vn/can-canh-xe-thiet-giap-cho-quan-chien-dau-xtc-02-do-viet-nam-san-xuat-voi-hoa-luc-manh-196250906105237793.htm (Người Lao Động, 6 Sep 2025; photo set)
5. https://vi.wikipedia.org/wiki/XTC-02
6. https://en.wikipedia.org/wiki/XTC-02
7. https://en.topwar.ru/270675-vetnamskij-bronetransporter-xtc-02.html (Kirill Ryabov, 15 Sep 2025; layout and RCWS description)
8. https://www.armyrecognition.com/archives/archives-land-defense/land-defense-2022/vietnam-army-unveils-new-indigenous-xtc-02-amphibious-4x4-apc (Army Recognition, 23 Aug 2022; 2022 prototype photos)
9. https://upload.wikimedia.org/wikipedia/commons/2/21/XTC-02.jpg (front three-quarter view)
10. https://upload.wikimedia.org/wikipedia/commons/7/70/Turret_of_XTC-02.jpg (weapon station close-up)
11. https://www.asianmilitaryreview.com/wp-content/uploads/2025/08/2-2.jpg (front three-quarter parade view)
12. [`XTC-03/SPEC.md`](../XTC-03/SPEC.md) in this repository, for the treatment of published heights and overhanging fittings
13. https://www.janes.com/defence-intelligence-insights/defence-news/land/special-report-vietnam-displays-new-military-equipment-in-hanoi-parade (Janes, A80 special report; 4x4 and rounded dimensions)
14. https://www.asianmilitaryreview.com/2026/12/videx-2026-vietnam-unveils-a-new-light-tank-and-8x8-apc-foc/ (Asian Military Review, Dec 2026)
15. https://e.vnexpress.net/photo/news/vietnams-three-homegrown-armored-vehicles-boast-advanced-firepower-and-mobility-5157595.html (VnExpress International, Dec 2026, photo essay on XCB-01, XTC-02 and XTC-03)

Reference photographs are third-party and are not included in this repository. No photo,
crop or overlay is included either.
