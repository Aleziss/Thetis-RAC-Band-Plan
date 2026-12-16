# Thetis RAC Band Plan

The [Radio Amateurs of Canada (RAC)](https://www.rac.ca/operating/bandplans/) HF band plan for **Thetis**, in one XML file: `Thetis_RAC_BP.xml`.

It covers **2200 m to 10 m**, including the Canadian **60 m** allocation (July 2022): 5332, 5348, 5373 and 5405 kHz, and the 5351.5 – 5366.5 kHz segment.

---

## Easiest way: VA2CST Mods

The file is built into [OpenHPSDR-Thetis-HL2-Mods](https://github.com/Aleziss/OpenHPSDR-Thetis-HL2-Mods) (MI0BOT Thetis v2.10.3.15 for the Hermes-Lite 2):

- it is included in the release zip, next to `Thetis.exe`;
- you turn it on with one checkbox: **Setup → General → H/W Select → Region → United States → Use RAC HF band plan**;
- the **60 m channels** (blue areas on the panadapter) also follow the Canadian allocation, which is not possible with the XML file alone;
- your settings database is never edited by hand, and the file is checked before it is used.

To use your own edited version of the file, place it next to `database.xml` (`%APPDATA%\OpenHPSDR\…`): it takes priority over the one next to `Thetis.exe`.

---

## Standard Thetis (without the mods)

With standard Thetis, the band plan can only be changed by editing the `BandText` table in `database.xml` by hand.

> [!WARNING]
> - **Back up `database.xml` first.** One XML error can stop Thetis from reading the database, and you may lose all your settings.
> - Thetis deletes overlapping `BandText` entries at startup. Remove the existing entries for the same frequencies (including the "2200M Band" and "630M Band" entries) before adding these.
> - Changing the region in Setup rebuilds the band plan and removes your changes.
> - The **60 m channels** cannot be changed this way: they are built into Thetis.

1. Close Thetis and back up `database.xml`.
2. In `database.xml`, replace the `<BandText>` entries from 2200 m to 10 m with the content of `Thetis_RAC_BP.xml`.
3. Start Thetis with the **United States** region.

---

## File format

A list of `<BandText>` entries. Frequencies are in **MHz**, with a dot as the decimal separator.

```xml
<BandText>
  <Low>21.083</Low>
  <High>21.089999</High>
  <Name>15M CW/Digital</Name>
  <TX>true</TX>
</BandText>
```

- `High` ends just before the next segment's `Low` (21.089999 → 21.090), with no gaps and no overlaps.
- `TX` only changes the label colour in Thetis. It does not change where Thetis allows you to transmit.

---

## Source

Band plan: [Radio Amateurs of Canada](https://www.rac.ca/operating/bandplans/), [60 m](https://www.rac.ca/60metres/). Always check the current RAC band plan and your licence conditions.

Claude Perreault, VA2CST — 2026
