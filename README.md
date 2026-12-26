# Wolf eBUS register generator

Generate an [ebusd](https://ebusd.eu/) CSV configuration from register metadata
published by Wolf in the
[`zivillian/ism7mqtt`](https://github.com/zivillian/ism7mqtt) project. Heavaly 
based on the work by DragoSavov in this [discussion](https://github.com/john30/ebusd/discussions/779#discussioncomment-18666323).

Wolf devices expose many useful heating-system values over eBUS, but their
register documentation and ready-to-use ebusd configurations can be difficult
to find. This tool looks up the parameters for the Wolf device templates you
select and generates read rows, plus optional write rows, with the message IDs
and data types ebusd needs.

The project’s technical background, checksum derivation, write details, and
field notes by DragoSavov are preserved in [HISTORY.md](./HISTORY.md).

## Requirements

- Node.js (no npm packages are required)
- An internet connection on the first run, to download Wolf’s XML metadata

The XML files are cached alongside the script after download.

## Quick start

List the available device templates:

```sh
node wolf-registers.js --list
```

Find the template for your device, then generate a CSV for it:

```sh
node wolf-registers.js --device FGB --csv > fgb.csv
```

To include writable parameters where the metadata supports them:

```sh
node wolf-registers.js --device FGB --csv --write > fgb.csv
```

The generated file is a starting point for your ebusd configuration. Review it
and validate it with ebusd before installing or using it. In particular, take
care when enabling writes: a generated write row makes a parameter writable,
but it does not determine whether changing that value is appropriate for your
heating system.

## Generate a combined configuration

Pass a comma-separated list of template names to generate one CSV for multiple
devices:

```sh
node wolf-registers.js --device DHK_BM-2,MK_BM-2,WW_BM-2,WWSystem_BM-2,MM,ISM,CHA,BM-2 --csv --write > wolf-all.csv
```

Names are matched case-insensitively against the templates shown by `--list`.
The CSV contains rows from the selected templates. A register is identified by
its destination address, read ID, type, divider and unit:

- The same register at the same address is emitted only once. If a later
  template is skipped this way, a summary on stderr says how many entries were
  skipped and suggests `--address`. Example: `DHK_BM-2,MK_BM-2` without
  `--address` gives only the `dhk` class, because both templates share their
  registers at `08`.
- Metadata variants share an ID but use a different type, divider or unit. For
  example, TelegramNr 410 is listed as `PRELOAD_Firmware` (UIN) and as
  `Firmware` (SIN/100), and the MM input E1 is listed as a digital value and as
  a temperature. ebusd accepts only one definition per address and ID
  (otherwise it stops loading with `ERR: duplicate entry, duplicate ID`), so
  the first definition is active and every further variant is emitted
  commented out (`#r5,...`) and listed on stderr. If a variant matches your
  device better, comment out the active row and uncomment the variant.

Register names are made unique within their generated class. A single selected template uses the
`heating` class by default; combined output derives a class from each template
name. Use `--class <name>` to override the class (for example,
`--device FGB --class heating --csv`).

Read rows target address `08` by default. If you have confirmed the eBUS
address for each selected template, map templates to addresses with
`--address`:

```sh
node wolf-registers.js --device DHK_BM-2,MK_BM-2 --address DHK_BM-2=08,MK_BM-2=85 --csv > wolf-test.csv
```

Only use addresses verified for your installation; the template metadata does
not provide this mapping. The address must be a slave address: master
addresses and the reserved values `a9`, `aa` and `fe` are rejected.

Write rows go to the master address that belongs to the read address. On eBUS
this is the read address minus 5, for example `08` -> `03` or `35` -> `30`.
These writes use the ID `00<TelegramNr LE>` and the suffix `9d010000`.

If the read address does not belong to a master (for example `85` for a BM-2
mixer circuit or `51` for an MM), the write goes directly to the read address,
as ISM7 does it: ID `80<TelegramNr LE>` and suffix `5d010000`. ISM7 varies the
first byte, but the devices also accept `80`. An MM answers with an empty
response. A BM-2 at `85` applies the value but sends ebusd no response, so
ebusd logs a read timeout and repeats the write; the value is still set.

Verified so far: `08` -> `03` (see [HISTORY.md](./HISTORY.md)), `35` -> `30`,
and direct writes to `51` and `85`, each by writing a value and reading it
back. Treat writes to other addresses as untested; the generator prints a
warning for them.

Generated ebusd names cannot begin with a number. The generator moves a
numeric-leading first segment to the end of the name: for example,
`1x Warmwasser` becomes `warmwasser_1x`, and `2 Warmwasser` becomes
`warmwasser_2`. If the resulting name still starts with a number, it receives
a `num_` prefix (for example, `0 - 10 V GLT` becomes
`num_10_v_glt_0`). Regenerate existing CSV files to apply the updated naming.

You can omit `--write` to generate read rows only. Without `--csv`, the script
prints a register listing, including value lists and parameters without a
TelegramNr. Use `--csv` to request ebusd output.

## Identifying your template

Run `node wolf-registers.js --list` and compare the `WRSDeviceIds` values with
your device's eBUS scan information. For example, a scan may show an ID such as
`" &"`; those characters represent bytes `0x20 0x26`, and `0x26` matches the
`WRSDeviceIds` value for the `FGB` template. The detailed matching example and
background are in [HISTORY.md](./HISTORY.md).

## What the generator does

The script downloads Wolf's `parameter.xml`, `converter.xml`, and `device.xml`
metadata, joins device parameters to their converter definitions, and maps
supported Wolf types to ebusd types. Read IDs use the checksum implemented by
the script; write IDs use the separate, unchecked write format described in
[HISTORY.md](./HISTORY.md).

Type mapping:

| Wolf metadata | ebusd CSV |
|---|---|
| Numeric types (`US`, `SS`, `SS10`, ...) | `UIN`/`SIN` with divider |
| Value list (`KeyValueList`, e.g. `0;Keine;1;3 kW`) | ebusd value list `0=Keine;1=3 kW`, so ebusd and Home Assistant show the text |
| Bitfields (one parameter per bit of a telegram) | one message `bits_<TelegramNr>` with one `BIn` field per bit |
| Time (`BM2Time`) | `VTM` (hh:mm) |
| Date (`BM2Date`) | raw `UIN` named `<name>_raw`; see below |

Bitfields: Wolf defines each bit as its own parameter, but ebusd accepts only
one message per address and ID. The generator therefore combines all bits of a
telegram into one message with one field per bit. ebusd only moves on to the
second byte after bit 7, so a field named `reserved` pads the first byte when
needed. If several selected templates define bits of the same telegram at the
same address, they are merged into one message in the class of the first
template. To hide the padding field in Home Assistant, add `^reserved$` to the field filter:
`--mqttvar=filter-non-field=^sensor$|^reserved$`.

Dates: `BM2Date` packs the date into bits (day in bits 0-4, month in bits 5-8,
year in bits 9-15, each with an offset), which no ebusd type can decode. The raw
value is emitted instead, and can be decoded in Home Assistant with a template
such as:

```jinja
{% set v = states('sensor.ebusd_bm_2_datum_ende_raw') | int(0) %}
{{ '%04d-%02d-%02d' | format(2000 + (v // 512), (v // 32) % 16 + 1, v % 32 + 1) }}
```

Poll priority: ebusd polls a message with priority `rN` about every N-th
poll round, so a lower number means more frequent updates. Wolf marks
measured values as read-only, which the generator uses:

| Priority | Parameters |
|---|---|
| `r1` | read-only values with a unit (temperatures, pressure, power) and bitfields (pumps, compressor) |
| `r3` | other read-only values (status, operating mode, firmware) |
| `r9` | settings |

ebusd itself polls one message per `--pollinterval` seconds. Values that
another bus participant (for example an ISM7 module) reads are also picked up
passively as they appear on the bus. Note that the stock `mqtt-hassio.cfg`
sets `filter-seen = 5`, which caps the priority of every message published to
Home Assistant at 5; use `--mqttvar=filter-seen=1` to keep the generated
priorities.

The stock `mqtt-hassio.cfg` also announces every numeric value with `temp` in
its name as a temperature, whatever its unit. Home Assistant then rejects
controller gains such as `pi_regler_raumtemperatur_kp` (`K/K`) with `The unit
of measurement ... is not valid together with device class temperature`. This
option announces read values whose unit starts with `K/` as plain measurements
instead:

```yaml
- '--mqttvar="type_switch-r-number=sensor,,measurement = ,K/"'
```

Keep both pairs of quotes in the compose file: without the inner ones, ebusd
splits the value at its commas. `docker-compose.ebusd.yml` already contains
this line.

Write rows are only generated for parameters Wolf marks as editable (numeric
input or selection list, not read-only). Time and date parameters are read-only
in the generated CSV.

Some values that Wolf marks read-only can still be written over eBUS. An
example is the BM-2 SmartHome set values, which an external SmartHome system
writes instead of the ISM7. `--writable` forces write rows for the TelegramNrs
you list:

```sh
node wolf-registers.js --device WW_BM-2,BM-2 --address WW_BM-2=35,BM-2=35 \
  --csv --write --writable 10903,10904 > wolf.csv
```

The generator lists the forced TelegramNrs on stderr, along with any it could
not force (unknown numbers, parameters without a numeric or selection input,
bitfields, time and date values, and devices without a write address). Test each forced value first: write the value it
already has, then a small change, and read it back after each write. A value
the device accepts may still have no effect. A BM-2, for example, stores the
SmartHome set values but keeps passing its own set values to the heat
generator while `busconfig_smarthome_system` reports no connected SmartHome
system, even with `freigabe_smarthome` enabled. The `bits_10923` fields show
whether a circuit is controlled by the BM-2 or by SmartHome.

### Home Assistant input fields for write rows

ebusd's stock `mqtt-hassio.cfg` creates no Home Assistant entities for Wolf
write messages. It skips writable messages with more than one field, and every
Wolf write has two: the value and the constant `9d010000` suffix. ebusd still
accepts writes on `<prefix>/<class>/<name>/set`, so the entities can be
defined in Home Assistant instead. `--ha-yaml` prints them in place of the CSV:

```sh
node wolf-registers.js --device WW_BM-2,BM-2 --address WW_BM-2=35,BM-2=35 \
  --write --ha-yaml 19,10912 > ebusd_write.yaml
```

Pass `all` or a list of TelegramNrs. Use the same `--device`, `--address` and
`--writable` options as for the CSV, so that classes and names match. Numeric
values become `number` entities with the range, step and unit from the
metadata. Off/on value lists (`0=Aus;1=Ein`, `Nein/Ja`, `inaktiv/aktiv`,
`deaktiviert/aktiviert`) become `switch` entities, other value lists `select`
entities. Merge the output into the
`mqtt:` section of `configuration.yaml`, or load it as a package: add
`homeassistant: packages: !include_dir_named packages` to `configuration.yaml`
and save the file as `packages/ebusd_write.yaml`. Package names must not
contain `-`. The topics assume ebusd runs with
`--mqttjson` and the default topic prefix `ebusd`; pass `--mqtt-prefix` if
yours differs. `--ha-yaml` implies `--csv`. Selecting only the values you need
is safer than `all`, because many heat pump settings are meant for service
technicians; `all` also includes values forced with `--writable`. The
`unique_id` contains the MQTT prefix, so changing the prefix later creates new
entities in Home Assistant. Each entity is attached to the device that ebusd's
own discovery creates: name `<prefix> <class>`, identifier `<prefix>_<class>`
with `/` and other non-alphanumeric characters replaced by `_` (for the
default prefix, `ebusd cha` and `ebusd_cha`). Pass `--mqtt-prefix` exactly as
ebusd's `--mqtttopic` without a trailing `/`, or omit it if ebusd runs without
`--mqtttopic`. Commented-out variant rows get no entity.

Not every metadata entry can be emitted: other unsupported data types and
parameters without a TelegramNr (for example counters that Wolf combines from
several telegrams) are skipped in CSV output; the non-CSV register listing
includes them for reference. Generated rows should be checked against your
device and ebusd version before use. The CSV header documents each selected
template's DTID and WRSDeviceIds, plus the read-ID checksum and write format.

## Project history

See [HISTORY.md](./HISTORY.md) for the original technical write-up, checksum
investigation, write examples, and troubleshooting notes.

## Credits

- [DragoSavov](https://github.com/DragoSavov) wrote the
  [original script and write-up](https://github.com/john30/ebusd/discussions/779#discussioncomment-18666323)
  this project is based on, including the derivation of the read-ID checksum
  and the write format.
- hansg described the checksum polynomial `0x5C` in the
  [FHEM forum](https://forum.fhem.de/index.php?topic=50352) back in 2017.
- [dktzde](https://github.com/dktzde) used that polynomial to correct the
  register IDs in their own Wolf configuration.
- [realResi](https://github.com/realResi) pointed out this earlier history and
  [confirmed the checksum and write format](https://github.com/john30/ebusd/discussions/779#discussioncomment-20743115)
  on a Wolf CGG-2 with a first-generation BM.
- [zivillian/ism7mqtt](https://github.com/zivillian/ism7mqtt) provides the
  Wolf parameter metadata.
