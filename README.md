# AI ELM MCP server

AI ELM lets your AI assistant read your car. The AI ELM phone app talks to the car through an ELM327 OBD2 adapter
(Bluetooth LE or Wi‑Fi); this MCP server passes the assistant's requests to the app and brings the answers back. Ask
"check my car" and the assistant reads the check engine light, the fault codes with the freeze frame, readiness and
live sensor data, and explains what is wrong and what to check first.

![Claude checks a car through AI ELM, then the same data in the app](media/aielm-demo.gif)

- Car server: `https://aielm.online/mcp/car` (Streamable HTTP, OAuth 2.1, sign in with your AI ELM e‑mail)
- Free fault-code catalog, no sign-in: `https://aielm.online/mcp`
- App: [Google Play](https://play.google.com/store/apps/details?id=com.aielm.app) · [App Store](https://apps.apple.com/app/id6823941970)
- Website: [aielm.online](https://aielm.online) · [Setup guide](https://aielm.online/en/assistant) · [Privacy policy](https://aielm.online/privacy)
- Listed on [Glama](https://glama.ai/mcp/connectors/online.aielm/aielm) and the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=online.aielm) as `online.aielm/aielm`

## Connect

**Claude (claude.ai, desktop, mobile):** Settings → Connectors → Add custom connector → `https://aielm.online/mcp/car`.
Sign in with the e‑mail you use in the AI ELM app (a code comes by letter). Reading the car comes with the AI ELM
subscription; the sign-in page offers it, and the fault-code tools stay free.

**Claude Code:** `claude mcp add --transport http aielm https://aielm.online/mcp/car`

Then open AI ELM on your phone, connect to the adapter with the ignition on, and ask the assistant.

## Tools

| Tool | What it does |
| --- | --- |
| `vehicle_status` | Is the phone connected to the car; adapter, protocol, VIN, battery voltage, check engine light, stored code count, monitors not ready, supported channels |
| `read_dtcs` | Stored, pending and permanent codes with names and severity, freeze frame, readiness, distance since clear, IUMPR |
| `read_live_data` | Current sensor values, optionally several readings with min/max/avg |
| `start_recording` / `stop_recording` | Record live data on the phone (presets: mixture, warm-up, power, acceleration, misfire); stop returns a per-channel summary with a trend |
| `list_reports` / `get_report` | Reports saved in the app and synced to your account, without the car |
| `decode_dtc` / `search_dtc` | What a fault code means, symptoms, causes, whether you can drive — free, 12 languages |

The phone answers only while AI ELM is connected to the car. The server only relays requests and keeps them until the
phone answers. Read-only: the assistant cannot clear codes or change anything in the car.

## Without an assistant

The same fault-code catalog is on the website, one page per code with the meaning, symptoms, causes and whether
the car can be driven: [aielm.online/en/codes](https://aielm.online/en/codes). Guides answer the common questions
about adapters and batteries, for example
[ELM327 and iPhone: which adapter works](https://aielm.online/en/guides/elm327-iphone),
[how to check an EV battery before buying](https://aielm.online/en/guides/ev-battery-before-buying) and
[check engine light on or flashing: can I keep driving?](https://aielm.online/en/guides/check-engine-light-can-i-drive).
