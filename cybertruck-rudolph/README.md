# Cybertruck Rudolph antlers + nose (modified)

Modified versions of two MakerWorld designs by **Pops** ([@popsgg](https://makerworld.com/en/@popsgg)) for a Tesla Cybertruck:

- Antlers: [Cybertruck Reindeer Rudolph Antlers (Roof Bracket)](https://makerworld.com/en/models/2077036-cybertruck-reindeer-rudolph-antlers-roof-bracket) by Pops
- Nose: [Cybertruck Rudolph Nose](https://makerworld.com/en/models/2133079-cybertruck-rudolph-nose) by Pops

Both originals are licensed CC BY-NC-SA 4.0. These modified files are shared under the same license (see [License](#license)).

## Antlers: replaceable roof base plate (v19)

Files: `rudolph_antlers_v19_black_ASA_P2S.3mf` and `rudolph_antlers_v19_silk_PLA_P2S.3mf`.

**What changed:** On Pops' original, the bottom two antler base pieces have a built-in 5 mm bolt flange. That flange is replaced by a separate, replaceable slotted roof base plate (v19) with a Ø6 mm D-flat cross pin breakaway joint. The roof bracket can then be swapped, or printed on its own in ASA, without reprinting the antlers. The plate and pin are the breakaway ("fuse") parts. Everything above 32.5 mm is unchanged from Pops' original.

Each 3MF is **one antler** on 3 plates. The antler is symmetric about its glue seam (y = 0), so print every plate **2×** for the pair and **do not mirror** anything, including the plate (it has a flat rear face).

| Plate | Contents |
|-------|----------|
| Plate 1 | Roof plate v19 + 2 cross pins (1 + spare) |
| Plate 2 | Base half 1, tine halves, 2 seam clips |
| Plate 3 | Base half 2, beam halves |

**Washers:** The washers sit under the nuts, on top of the plate. Where the bolt sits at the nominal slot position (29.8 mm from the centre line) or further out, standard Ø19.6 mm washers fit. At the **inward** end of the slot, the largest washer that fits is **Ø15 mm** OD. Snug the nuts; don't crush the plastic plate.

**Print notes**

- **Black ASA:** 0.20 mm layers, 100 °C bed, fan off for the first 5 layers, outer brims, no supports. AMS slot 4 in the file.
- **Silk PLA:** 0.16 mm High Quality, 50 mm/s outer wall, Archimedean Chords top surface, no brim, no supports. No AMS slot is fixed; pick the silk PLA slot when sending.

## Nose: 3-magnet frunk mount

File: `cybertruck_rudolph_nose_magnet_3mag_scoops_P2S_PLA.3mf`.

**What changed:** Pops' nose mounts with double-sided tape. This version mounts to the frunk with **3 magnets in a triangle**, held in 0.5 mm recesses, on **M4 heat-set insert bosses** (for Kadrick M4×8 inserts + M4 studs). It adds **two hidden, shallow finger scoops** on opposite sides of the back edge, so the nose comes off cleanly without prying on the stainless steel.

**Print notes:** Support-free, flat back on the bed, 0.20 mm layers, 4 walls, 15% gyroid, PLA.

## Hardware / Parts

Any parts that match the specs below will work. The Amazon links are suggested options, not required brands.

**Nose (3-magnet mount)**

| Part | Qty | Spec |
|------|-----|------|
| Pot magnets with M4 threaded boss | 3 | Ø16 mm face, 5 mm body, 13 mm overall including the 8 mm boss, boss Ø6.02 mm, M4 thread about 6.6 mm deep |
| Brass heat-set inserts | 3 | Kadrick M4×8 (tip 5.0 mm, widest knurl about 5.5 mm). The printed insert hole is 5.10 mm, confirmed on a test coupon. Heat-set from the open magnet-pocket side, through the boss bore. |
| M4 studs | 3 | About 15.5 mm long, cut from 25 mm M4 bolts (about 6 mm into the magnet + 1.5 mm gap + 8 mm into the insert) |

**Suggested options for the nose (Amazon)**

| Part | Suggested option |
|------|------------------|
| Pot magnets (3) | [VNDUEEY 45 Pack 25 LBS Magnetic Hooks](https://www.amazon.com/dp/B0FJ8CCBDY). Unscrew the steel hooks and use the magnet bases, which have a threaded hole. The listing gives the size as 0.63 inch (about 16 mm). Check that the thread is M4 and that the base matches the specs above before relying on it. |
| Heat-set inserts (3) | [Kadrick 520Pcs M2–M5 Threaded Inserts Assortment Kit](https://www.amazon.com/dp/B0D5V3TZLB). Use the M4×8 brass inserts from the kit. |
| M4 studs (3) | [Besitu 1760pcs M2–M5 Metric Screw Assortment Kit](https://www.amazon.com/dp/B0C38YFL3D). Cut M4 bolts down to about 15.5 mm studs. The listing gives the kit's M4 bolt lengths as 8, 12, 16 and 20 mm, so start from a 16 or 20 mm M4 bolt. |

**Antlers (per antler)**

| Part | Qty | Spec |
|------|-----|------|
| Roof studs/bolts with nuts and steel flat washers | 2 | Same as on the original antler mount. The bolt size is not recorded here. |
| Gel super glue | as needed | Pops used Loctite Super Glue Gel Control. For ASA, test the glue (or an acetone slurry) on scrap first. |

The washers sit under the nuts, on top of the plate. See the washer note above for the Ø19.6 mm and Ø15 mm limits. No other hardware: the antler pieces are joined with glue and the printed seam clips, and the plate is held by the printed D6 cross pin.

## Files

| File | Notes |
|------|--------|
| `rudolph_antlers_v19_black_ASA_P2S.3mf` | Antler + v19 roof plate, black ASA, P2S |
| `rudolph_antlers_v19_silk_PLA_P2S.3mf` | Antler + v19 roof plate, silk PLA, P2S |
| `cybertruck_rudolph_nose_magnet_3mag_scoops_P2S_PLA.3mf` | Nose, 3-magnet mount with finger scoops, PLA, P2S |

## License

This `cybertruck-rudolph/` folder is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): attribution to Pops, non-commercial use only, and share-alike. It matches the license of Pops' originals.
