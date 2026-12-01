# Canada Mesh

**Live:** https://canadamesh.meshmonitoring.com

A Canada-wide **Meshtastic** edition of the Krabs Lagoon, with the Bearspaw Den artwork. Nodes are grouped into
one island per province (from the MQTT topic, e.g. `msh/CA/AB/...` → Alberta), laid out roughly west to east.

Built on **[Krabs Lagoon](https://github.com/n30nex/Krabs-Lagoon)** by **n30nex** / [Canadaverse](https://canadaverse.org/)
(used with permission), and on our MeshCore editions [YYC Krabs Lagoon](https://github.com/wykweb/krabsyyc) and
[Bearspaw Den Mesh](https://github.com/wykweb/bearspaw-den).

## How it works

- `mt_feeder.py` listens read-only to the Canadaverse Meshtastic MQTT (`msh/CA/#`), decodes the protobuf packets and
  keeps a rolling 7-day picture: nodes (names and roles from NodeInfo / MapReport), MQTT gateways, and links from
  direct receptions (0 hops to a gateway), NeighborInfo and traceroutes. Every minute it writes the Lagoon's
  `data/snapshot.json`; its state is saved every 5 minutes so a restart keeps the picture.
- Only the **public default key** is used. Packets on private channels count as "node heard" and nothing else.
- No positions, public keys, message text, node IDs or broker details are published; node ids are salted hashes.
- `brand_yyc.py` gives the shared look and features (neon links, 7-day view, header links, Bearspaw art);
  `brand_canada.py` then switches the wording to Meshtastic (Router / Client / Gateway) and the islands to provinces.

## Roles

| Lagoon | Meshtastic role |
| --- | --- |
| Router | ROUTER, ROUTER_CLIENT, REPEATER, ROUTER_LATE |
| Client | CLIENT, CLIENT_MUTE, CLIENT_HIDDEN, CLIENT_BASE |
| Other | TRACKER, SENSOR, TAK, TAK_TRACKER, LOST_AND_FOUND, or no NodeInfo yet |
| Gateway | any node uplinking to MQTT (filter + "MQTT gateway" in the inspector) |

## Run

```sh
MQTT_USER=... MQTT_PASS=... docker compose up -d
```

Settings: `MQTT_HOST` (default `mqtt.mt.gt`), `MQTT_PORT` (1883), `MQTT_TOPIC` (`msh/CA/#`), `MQTT_USER`, `MQTT_PASS`,
`UPSTREAM_REF` (pinned upstream commit). Tests: `python -m unittest discover tests` with `LAGOON_UPSTREAM` pointing
at an upstream checkout.
