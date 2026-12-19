# Ubiquiti U6-LR board reconstruction (work in progress)

A KiCad 10 reverse-engineering project for the Ubiquiti U6-LR access point board (part placement, part identification,
nets traced from real boards), published as an interactive boardview for repair work.

> [!WARNING]
> **Unofficial, incomplete and possibly wrong.**
> * **Not official.** Not made, endorsed or checked by Ubiquiti Inc., and not based on official schematics or layout
>   files. "Ubiquiti" is a trademark of Ubiquiti Inc.; this project is not affiliated with it.
> * **Made by a hobbyist.** Reverse engineered by an untrained hobbyist from photos and multimeter probing, not by an
>   electronics professional.
> * **Incomplete and possibly wrong.** Many parts are unidentified and most nets are untraced. Positions, values, part
>   numbers and connections may be wrong, and your board version may differ.
> * **Use at your own risk.** Board-level repair can destroy hardware and can be dangerous; the PoE section carries about
>   48 V. Check everything against your own board, your own measurements and the manufacturers' datasheets before you
>   solder or apply power. Provided "as is" with no warranty of any kind; the authors and contributors accept no
>   liability for any damage or injury.

## Board versions

The version is printed on the board near the bottom edge.

| Version | KiCad board | State |
|---|---|---|
| `11-01078-02` | `U6-LR.kicad_pcb` | LM5072 PoE section. Most parts placed, many still unidentified; has known meter readings |
| `11-01078-01` | `11-01078-01.kicad_pcb` | Different PoE section. Early: only the PoE area and some connectors so far |

Only the component side is photographed. Labels and brand names are covered in the photos.

## Repository

| Path | What |
|---|---|
| `U6-LR.*`, `11-01078-01*` | KiCad boards and schematics. The board photo is embedded on `Eco1.User` |
| `U6-LR.pretty/`, `symbols/` | Project footprints and symbols |
| `boardview/U6-LR-readings.csv` | Known good and faulty meter readings |
| `boardview/outline.json` | Traced board edge |
| `boardview.toml`, `.github/workflows/boardview.yml` | Boardview settings and build, using [kicad-boardview](https://github.com/dpetzel/kicad-boardview) |

## Notes

* `LITAI_PT-020647-1_20x20_2x6_P3.2mm` (T2, PoE transformer): no datasheet found; pitch, pad size, lead span and pin
  numbering are estimated from photos.
* U14 is a MediaTek MT6380N PMIC in a 5x5 mm, 40-pin package.
* Footprints are for locating and probing parts. Don't use them for fabrication without checking them.

## License

[CC BY-SA 4.0](LICENSE) for the original work here. Third-party symbols and footprints keep their own terms.
