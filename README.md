# knx-iot-router

Software KNX IoT Router — connects KNX IoT Point API devices to classic KNX TP installations without dedicated router hardware.

> **Status:** Concept / Early Design — contributions and discussion welcome.

---

## Motivation

The **KNX IoT Point API** (KNX Specification 3/10/5) enables IP-native KNX devices running on microcontrollers and embedded platforms, communicating via CoAP/CBOR over IP — without requiring a KNX TP physical layer.

To integrate these devices into existing **KNX TP installations**, a KNX IoT Router is required — a bridge between the KNX IoT Stack (IP side) and the KNX TP bus. Dedicated hardware routers exist but are expensive and closed-source.

**This project aims to fill that gap** with an open-source software implementation, built on top of [semantic-knx-gateway](https://github.com/Noschvie/semantic-knx-gateway).

---

## Architecture

```
KNX IoT Point API Device    KNX IoT Point API Device
  (CoAP/CBOR, S-Mode)         (CoAP/CBOR, S-Mode)
         ↓                           ↓
         └──────────┬────────────────┘
                    ↓  CoAP / UDP / IP
           [ knx-iot-router ]
            CoAP Server
            Group Object Table
            S-Mode Routing
                    ↓  REST API
           [ semantic-knx-gateway ]
            KNXnet/IP Tunneling
            State Management
            Digital Twin / Timeseries
                    ↓  KNXnet/IP
            KNX/IP Interface
                    ↓  KNX TP
               KNX TP Bus
                    ↓
          Classic KNX TP Devices
```

`knx-iot-router` sits between KNX IoT Point API devices and `semantic-knx-gateway`, translating between the KNX IoT Stack (CoAP/CBOR/S-Mode) and the REST API of `semantic-knx-gateway`.

`semantic-knx-gateway` handles all KNX TP bus communication and remains unchanged — `knx-iot-router` is just another API client.

---

## How It Works

### IoT → TP (write)

1. A KNX IoT Point API device sends a CoAP PUT to `/a/gos/{id}` (Group Object)
2. `knx-iot-router` resolves the Group Address from the Group Object Table
3. Issues a REST PUT to `semantic-knx-gateway /api/v1/datapoints/values`
4. `semantic-knx-gateway` writes the value onto the KNX TP bus

### TP → IoT (notify)

1. A KNX TP telegram arrives at `semantic-knx-gateway`
2. `knx-iot-router` receives a CoV notification via HTTP callback subscription
3. Looks up subscribed KNX IoT devices for that Group Address
4. Sends a CoAP Notify to all subscribed devices

### Device Discovery

KNX IoT Point API devices are discovered via CoAP Multicast (`/.well-known/core`) or registered statically in configuration.

---

## Dependencies

| Dependency | Purpose |
|---|---|
| [semantic-knx-gateway](https://github.com/Noschvie/semantic-knx-gateway) | KNX TP bus access, State Management, REST API |
| [node-coap](https://github.com/mcollina/node-coap) | CoAP Server/Client |
| [cbor](https://github.com/hildjj/node-cbor) | CBOR encoding/decoding |

### Prerequisites

- A running instance of `semantic-knx-gateway` connected to a KNX/IP Interface
- Node.js 18+
- A KNX installation with at least one KNX/IP Interface (Tunneling)

---

## Planned Features

- [ ] CoAP Server with Group Object Table (`/a/gos`)
- [ ] S-Mode message routing (IoT → TP, TP → IoT)
- [ ] CoAP Multicast device discovery (`/.well-known/core`)
- [ ] HTTP callback subscription to `semantic-knx-gateway`
- [ ] Static device/GA configuration
- [ ] Optional DTLS support

---

## Reference

- [KNX Specification 3/10/5 — KNX IoT Stack](https://www.knx.org)
- [KNX Specification 3/10/4 — KNX IoT 3rd Party API](https://www.knx.org)
- [KNX-IOT-POINT-API Reference Implementation](https://github.com/KNX-IOT/KNX-IOT-POINT-API)
- [semantic-knx-gateway](https://github.com/Noschvie/semantic-knx-gateway)

---

## Status

This project is in the **concept and early design phase**. No code yet — the goal right now is to:

1. Validate the architecture with the KNX IoT community
2. Understand the KNX IoT Stack specification (3/10/5) in detail
3. Build a proof-of-concept CoAP server with basic Group Object Table
4. Define the integration interface with `semantic-knx-gateway`

---

## Contributing / Discussion

This project is looking for contributors and feedback from the KNX IoT community.

If you are working on KNX IoT Point API devices, have experience with the KNX IoT Stack specification, or are interested in the routing problem — please open an issue or start a discussion.

**Open questions:**
- Which parts of KNX Spec 3/10/5 are strictly required for a minimal viable router?
- Are there existing CoAP/S-Mode implementations in Node.js or Python that could serve as a base?
- Which KNX IoT Point API devices should be the first target for interoperability testing?
