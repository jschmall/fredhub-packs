# fredhub-packs

Rail data packs for [fredhub](https://github.com/jschmall/fredhub).

A data pack is one JSON file for one railroad line. It can give the names, mileposts and positions of the signal sites, and the directions of the line.
With the pack of a line, fredhub shows this data and you do not make the files yourself. A pack does not have the meaning of the signal codes.

**There are no packs here yet.**

## Use a pack

1. Find the file of your line in the folder `packs`. The name of the file has the number of the railroad and the number of the line.
2. Download the file.
3. Import the file into fredhub. The [fredhub guide](https://github.com/jschmall/fredhub/blob/main/docs/line-data.md#data-packs) shows how.

Your own values in fredhub always come first. A pack does not change them.

> **Do not use a pack for the safety of persons or trains.** The data can be incorrect or old. It does not come from a railroad.

## Give a pack

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. **A pack can show where you live.**

## License

The packs have the [Open Database License (ODbL) 1.0](LICENSE). You can use, change and share them. If you publish a changed version, these are
the most important conditions:

- Name the source: "fredhub-packs, ODbL 1.0".
- Give your version the same license.

This is a summary. The text in [LICENSE](LICENSE) has priority.

Some positions come from OpenStreetMap: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0.
Each pack names its sources.
