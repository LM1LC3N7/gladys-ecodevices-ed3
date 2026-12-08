# gladys-ecodevices-ed3

[Gladys Assistant](https://gladysassistant.com) integration for the **GCE
Electronics Eco-Devices 3** (up to three in one installation), through its
local HTTP API and an API key: the counters (teleinfo, consumption,
production, injection, storage, water, gas), the power of the current
clamps, the mains voltage, the two relays (read only unless you list them),
the X-8R outputs (read only) and the X-THL sensors.

- Counters: lifetime indexes, never 0; a jump or a drop is held back until
  you accept it ("Accept the held index", two clicks; an accepted jump is
  counted in full by Gladys). Counters fed by a current clamp or a pulse
  input are named after it ("T1-EDF · Consumption (C11)").
- Clamps: the power in W, signed: positive in the direction of the clamp's
  `ID_Logger_tore` counter, negative in that of its `ID_Logger_tore_neg`
  one; whether that is consumption or production is set on the ED3 (the
  counter's name says it).
- One Eco-Devices 3 per slot: the same box in two slots is refused (its
  energy would be counted twice).
- Relays: read only unless listed in "Relays Gladys may drive"; switching a
  listed relay off goes before anything.
- The API key is never written in the logs nor in `/data`.
- Each Eco-Devices 3 keeps its devices (known by its MAC address when its API
  gives one, else by its address): another one never gets their values nor
  their commands (but at the same address when it gives no MAC: see the guide).

Answers recorded on a real ED3 (cce66's, a member of the Gladys forum,
firmware 1.3.0) and replayed in the tests: counters, clamps, voltage. Not
seen on a real one: X-8R, X-THL, gas and tariff indexes (at 0 or absent
there). Commands not tested on a real device. Not affiliated with GCE
Electronics.

User guide: [English](docs/en.md) · [Français](docs/fr.md).

## Development

```bash
npm install
npm test
npm run lint
npm run format:check
```

See `CLAUDE.md` (architecture, rules) and `TODO.md` (status, decisions).
Licensed under the Apache License 2.0; sources credited in
`THIRD_PARTY_NOTICES.md`.

GCE Electronics and its logo are trademarks of GCE Electronics. This integration is unofficial and is not affiliated with, endorsed or sponsored by GCE Electronics.
