# Give a data pack

Thank you for your help. This guide shows how to make a pack, do a check of it, and send it.

## Before you start

**A pack can show where you live.** The line passes near your receiver, and each signal site has a position. Your account name is also public.

- Give a long line, or several lines. Five sites around a house tell more than a long line.
- A pack with only the sites that you heard shows the range of your receiver.
- If you are not sure, do not send the pack.
- You cannot take a pack back. Copies of a public file can stay on the internet after you delete it.

## Permitted sources

Use only data that you can give to others with the ODbL license. If the table tells you to ask first,
[open an issue](https://github.com/jschmall/fredhub-packs/issues/new) before you send the pack.

| Source | Permitted? | Condition |
|---|---|---|
| [FRA crossing inventory](https://data.transportation.gov/d/m2f8-22s6) | Yes | It is in the public domain. Name it as the source |
| [NTAD rail network](https://geodata.bts.gov/) of the US government | Yes | Name it as the source |
| [FRA rail mileposts, NTAD copy](https://geodata.bts.gov/datasets/e5e58263abd04ece8ec87a038d5f057c) | Yes | Use this copy. Its page says that it is a work of the US government for unrestricted public use. Name it as the source |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | Yes | Name it as the source. The pack must have the ODbL license and the text "© OpenStreetMap contributors" |
| Your own observations | Yes | Examples are a sign that you saw from a public place, and the order of the signals behind a train. Do not go on railroad property |
| Attachments of an FCC application | Site facts only | You can use coordinates, city names and site numbers. Do not use the file, its text or its maps. The applicant writes these files, not the US government. Read [Facts from an FCC attachment](#facts-from-an-fcc-attachment) first |
| Other public data | Ask first | Find its license, and put a link to it in your issue. "Public" does not always mean "free to use" |
| Files of ATCS Monitor, and layouts made for it | **No** | Only with the written permission of the authors |
| Timetables, track charts and lists of a railroad | **No** | Only with the written permission of the railroad |
| Tables of ITCMon | **No** | Their license is not known |
| Commercial maps, for example Google Maps | **No** | Their conditions do not permit it |

Do not copy a value from a source with **No**, also if you type it yourself. If you have a permission, put it in your issue.

### Facts from an FCC attachment

1. Open the attachment and read it. If it has a copyright or confidentiality notice, do not use it. [Open an issue](https://github.com/jschmall/fredhub-packs/issues/new).
2. Take only the facts for the sites of your line.
3. Name the applicant and the FCC file number as the source in the pack.
4. Put a link to the attachment in your issue. Write that you found no notice.
5. Use `inferred` for the positions, and for the match between a site in the attachment and a number that you received.

Do not attach the file of the applicant to your issue.

## Make the pack

You need Python 3 and a copy of [fredhub](https://github.com/jschmall/fredhub). The script sends nothing.

1. In fredhub, open **Signals**, **Rail information**, **Export a line**. Download the two files.
2. Open the file of the signal sites. Remove the rows that are not for others.
3. Go to the folder of your copy of fredhub.
4. Make the pack. The sources in this example are made up. Write your own:

   ```sh
   python3 scripts/data-pack.py make --waysides waysides.tsv --lines lines.tsv --license 'ODbL-1.0' \
       --source milepost='FRA crossing inventory' --source line='Order of the codes behind 12 trains' \
       --source 'Signs at the track' -o pack.json
   ```

5. If the script shows an error, correct the two files and do step 4 again. The script writes no file if there is an error.
6. If the script shows that the mileposts are not in the order of the group numbers, compare them with your sources. If they are correct, add the option `--any-order`.
7. Read each warning. Correct the data, or write in your issue why the data is correct.

You can make a pack without directions. Then do not use the option `--lines`.

The license is always `ODbL-1.0`. The [fredhub guide](https://github.com/jschmall/fredhub/blob/main/docs/line-data.md#make-a-data-pack) explains all options.

### Confirmed or inferred

Each value has a confidence:

- `confirmed`: you saw it at the place on two days, two persons saw it, or a public document shows it.
- `inferred`: you calculated it, or you found it from the order of events.

The position of a radio site is not always the position of the signal. If your source gives only the radio site, use `inferred`.

Two persons who used the same source are one source. If you are not sure, use `inferred`.

## Do a check of the pack

1. Do the check:

   ```sh
   python3 scripts/data-pack.py check pack.json
   ```

2. Make sure that the last line starts with `correct:`.
3. Open `pack.json`. Read all names and all sources.
4. Make sure that the file has no name of a person, no address, no station name and no position of a receiver.

The script examines the numbers, the area, the order of the mileposts and the sources. It also finds typical private text, for example an email address.
It cannot find all private text, and it cannot know if a position is true.

## Send the pack

1. Give the file the name `<railroad>-<line>.json`. For railroad 999 and line 1, the name is `999-1.json`.
2. [Open an issue](https://github.com/jschmall/fredhub-packs/issues/new) in this repository on GitHub, and attach the file.
3. Write these items in the issue:
   - the sources that you used
   - how you know the confirmed values
   - "I give this data with the ODbL 1.0 license, and I have the right to do this."

The maintainer reads the pack and does the check again. Then the maintainer adds the file to the folder `packs`.

## Correct a pack

Open an issue. Write the number of the site, the incorrect value, the correct value and your source.

If you send a corrected file, use the option `--revision` with a number that is 1 higher.
