# Canada Mesh

**Live:** https://canadamesh.meshmonitoring.com

A Canada-wide **Canadaverse Meshtastic**  (https://wiki.mt.gt/) edition of the Krabs Lagoon, with the Bearspaw Den artwork. Nodes are grouped into
one island per province, laid out roughly west to east.

## Provinces and the "Canada (msh/CA)" island

Each node is placed on a province island using, in order:

1. **The MQTT topic** it was heard on: `msh/CA/AB/...` → Alberta, `msh/CA/ON/...` → Ontario, and so on.
2. **Its own broadcast position** (Position or MapReport), mapped to a province by rough longitude/latitude bands.
   Only the province is kept; coordinates are never stored or published.
3. **Its gateway's province**: the MQTT gateway that uplinked it, if that gateway was placed by 1 or 2.

Nodes that match none of these sit on the **Canada (msh/CA)** island. These are mostly nodes using the short
`msh/CA` root (no province in the topic) that have not shared a position and were heard through a gateway that has
not either. The island shrinks as positions arrive.

## Names

Meshtastic nodes broadcast their name (NodeInfo) only every few hours. Until a node has done so, the collector
looks its name and role up in [MeshDash](https://meshdash.meshmonitoring.com/#traffic)'s 30-day history (refreshed every 30 minutes, when the
deployment provides a lookup source). Only nodes Canada Mesh has heard itself are named this way, and a name a
node sends itself always wins. Nodes unknown to both show as "Meshtastic xxxx" (last 4 hex digits of the node number).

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

## Role filters

The left-hand **Roles** filters use Meshtastic roles (hover a filter to see what it covers). The inspector shows the
node's exact role, e.g. `ROUTER_LATE`.

| Filter | Meshtastic roles | Icon / link colour |
| --- | --- | --- |
| Router | ROUTER, ROUTER_LATE, ROUTER_CLIENT | bear, green links |
| Repeater | REPEATER | bear, green links |
| Client | CLIENT, CLIENT_BASE | crab, orange / yellow links |
| Client mute | CLIENT_MUTE, CLIENT_HIDDEN | crab |
| Tracker / TAK | TRACKER, TAK, TAK_TRACKER, LOST_AND_FOUND | owl, cyan links |
| Sensor | SENSOR | owl, cyan links |
| Unknown | no NodeInfo received yet (and none in [MeshDash](https://meshdash.meshmonitoring.com/#traffic)) | owl, cyan links |
| Gateway (MQTT) | any node that uplinks to MQTT; also "MQTT gateway: Yes" in the inspector | (any) |

## Run

```sh
MQTT_USER=... MQTT_PASS=... docker compose up -d
```

Settings: `MQTT_HOST` (default `mqtt.mt.gt`), `MQTT_PORT` (1883), `MQTT_TOPIC` (`msh/CA/#`), `MQTT_USER`, `MQTT_PASS`,
`NAME_SEED_URL` (optional name-lookup source set by the deployment; empty = off),
`UPSTREAM_REF` (pinned upstream commit). Tests: `python -m unittest discover tests` with `LAGOON_UPSTREAM` pointing
at an upstream checkout.
