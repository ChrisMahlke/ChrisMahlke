Application Developer working on how people use AI systems and on the interfaces and agent workflows that connect models to real data.

## Current work

- **Agentic systems:** tool calling on the Claude, Gemini and OpenAI Responses APIs; Model Context Protocol (MCP) workflows with dynamic tool discovery.
- **Geospatial:** map applications on Google Maps Platform, ArcGIS, Mapbox and Apple MapKit; models grounded in Google Maps and external location data.
- **Fine-tuning:** QLoRA adapters for open-weight models with Hugging Face Transformers, TRL and PEFT.
- **On-device inference:** quantized GGUF models through llama.cpp on iPhone, and Apple's Foundation Models framework.

## Recognition

<a href="https://c3.ai/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/c3ai-dark.png"><img src="images/c3ai-light.png" width="36" height="48" align="left" alt="C3 AI"></picture></a>**C3 Agentic Hackathon, 2025**<br>
First place, UI/UX.

<a href="https://c3.ai/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/c3ai-dark.png"><img src="images/c3ai-light.png" width="36" height="48" align="left" alt="C3 AI"></picture></a>**LLM fine-tuning competition at C3 AI, 2025**<br>
First place across the company, judged on how much the model's grasp of the C3 AI Platform improved.

<a href="https://mapsplatform.google.com/"><img src="images/google-maps.png" width="36" height="48" align="left" alt="Google Maps Platform"></a>**Google Maps Platform Awards, 20 Year Anniversary, 2025**<br>
First place, [Art of the Map](https://mapsplatform.google.com/resources/blog/announcing-the-winners-of-the-first-annual-google-maps-platform-awards/#:~:text=Best%20of%20Art%20of%20the%20Map).

## Projects

### iOS Application Development

A collection of independently designed and developed native applications for Apple platforms.

<table>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/opisometer/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/opisometer-dark.png"><img src="images/opisometer-light.png" width="64" height="64" alt="Opisometer"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/opisometer/"><b>Opisometer</b></a><br>
Measures distance and area on Apple Maps, with an elevation profile for every route and 3D terrain you can place on a table in AR.<br>
Platforms: iPhone and iPad<br>
Technologies: <code>SwiftUI</code> <code>MapKit</code> <code>Swift Charts</code> <code>RealityKit</code> <code>ARKit</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/meridian/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/meridian-dark.png"><img src="images/meridian-light.png" width="64" height="64" alt="Meridian"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/meridian/"><b>Meridian</b></a><br>
Puts the sun, the moon, your heading and the time on one dial, with every position computed on the device.<br>
Platforms: iPhone, iPad and Apple Watch<br>
Technologies: <code>SwiftUI</code> <code>Metal</code> <code>WidgetKit</code> <code>ActivityKit</code> <code>watchOS</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/lociq/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/lociq-dark.png"><img src="images/lociq-light.png" width="64" height="64" alt="LOC IQ"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/lociq/"><b>LOC IQ</b></a><br>
Shows U.S. Census figures for the city you're in, from population and income to housing and commuting, with neighboring cities a swipe away.<br>
Platforms: iPhone, iPad and Apple Watch<br>
Technologies: <code>SwiftUI</code> <code>Core Location</code> <code>Census ACS API</code> <code>TIGERweb</code> <code>watchOS</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/motjuste/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/motjuste-dark.png"><img src="images/motjuste-light.png" width="64" height="64" alt="Mot Juste"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/motjuste/"><b>Mot Juste</b></a><br>
Finds the word you describe with Apple's on-device Foundation Models and a 125,000-word offline dictionary, and flags clichés and vague language in your sentences.<br>
Platforms: iPhone and iPad<br>
Technologies: <code>SwiftUI</code> <code>Foundation Models</code> <code>Natural Language</code> <code>SQLite</code> <code>CloudKit</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/broke/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/broke-dark.png"><img src="images/broke-light.png" width="64" height="64" alt="Broke"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/broke/"><b>Broke</b></a><br>
A private budget that never connects to a bank: type an amount, say it or photograph a receipt, and code checks every entry the model drafts.<br>
Platforms: iPhone, iPad and Mac<br>
Technologies: <code>SwiftUI</code> <code>SwiftData</code> <code>Foundation Models</code> <code>Speech</code> <code>Vision</code> <code>CloudKit</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/mahjong/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/sparrow-dark.png"><img src="images/sparrow-light.png" width="64" height="64" alt="Sparrow"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/mahjong/"><b>Sparrow</b></a><br>
Mahjong under four rule sets (Hong Kong, Riichi, Chinese Official and American) against computer opponents, with a coach or with friends nearby.<br>
Platforms: iPhone, iPad and Mac<br>
Technologies: <code>SwiftUI</code> <code>Swift packages</code> <code>Game Center</code> <code>Multipeer Connectivity</code> <code>Hummingbird</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/faraday/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/faraday-dark.png"><img src="images/faraday-light.png" width="64" height="64" alt="Faraday"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/faraday/"><b>Faraday</b></a><br>
Private AI chat that runs open-weight models such as Qwen, Llama, DeepSeek and Gemma on the device, with no server.<br>
Platforms: iPhone, iPad and Apple Watch<br>
Technologies: <code>SwiftUI</code> <code>llama.cpp</code> <code>GGUF</code> <code>Swift concurrency</code> <code>WatchConnectivity</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/move/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/move-dark.png"><img src="images/move-light.png" width="64" height="64" alt="Move"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/move/"><b>Move</b></a><br>
Your day's movement on a 24-hour dial lit by the sun, with a bar for every two minutes of steps.<br>
Platforms: iPhone and Apple Watch<br>
Technologies: <code>SwiftUI</code> <code>Metal shaders</code> <code>HealthKit</code> <code>Core Motion</code> <code>watchOS</code></td>
</tr>
</table>

Screens and details for each one are on my portfolio, [chrismahlke.github.io](https://chrismahlke.github.io/).

<br>

### Artificial Intelligence & Agentic Systems

Application engineering, large language model integration, model fine-tuning, on-device inference and intelligent workflows.

<table>
<tr>
<td width="90" valign="top"><a href="https://github.com/ChrisMahlke/falken"><picture><source media="(prefers-color-scheme: dark)" srcset="images/falken-dark.png"><img src="images/falken-light.png" width="64" height="64" alt="Falken"></picture></a></td>
<td valign="top"><a href="https://github.com/ChrisMahlke/falken"><b>Falken</b></a><br>
An offline chat app that runs a quantized Gemma model on the device through a Swift wrapper around llama.cpp.<br>
Platforms: iPhone and iPad<br>
Technologies: <code>Swift</code> <code>SwiftUI</code> <code>llama.cpp</code> <code>GGUF</code> <code>Gemma</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://github.com/ChrisMahlke/terraguard"><picture><source media="(prefers-color-scheme: dark)" srcset="images/terraguard-dark.png"><img src="images/terraguard-light.png" width="64" height="64" alt="Terraguard"></picture></a></td>
<td valign="top"><a href="https://github.com/ChrisMahlke/terraguard"><b>Terraguard</b></a><br>
Offline disaster-response triage that turns messy incident reports into strict JSON, ICS forms and radio phrasing, built for the OpenAI Hackathon.<br>
Platforms: Web, running locally or on a Google Cloud VM<br>
Technologies: <code>Python</code> <code>gpt-oss</code> <code>QLoRA</code> <code>Hugging Face</code> <code>Next.js</code> <code>MapLibre</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://github.com/ChrisMahlke/NeuroPulse"><picture><source media="(prefers-color-scheme: dark)" srcset="images/neuropulse-dark.png"><img src="images/neuropulse-light.png" width="64" height="64" alt="NeuroPulse"></picture></a></td>
<td valign="top"><a href="https://github.com/ChrisMahlke/NeuroPulse"><b>NeuroPulse</b></a><br>
Real-time stroke triage and hospital routing from streaming EMS data, with Vertex AI predictions on joined Kafka streams.<br>
Platforms: Web, on Confluent Cloud and Google Cloud<br>
Technologies: <code>Apache Kafka</code> <code>Vertex AI</code> <code>Gemini</code> <code>FastAPI</code> <code>WebSockets</code> <code>Next.js</code></td>
</tr>
</table>

<br>

### Geospatial Intelligence & Software Architecture

Spatial analytics, demographic analysis, cloud architecture and data-driven application development.

<table>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/chorographer/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/chorographer-dark.png"><img src="images/chorographer-light.png" width="64" height="64" alt="Chorographer"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/chorographer/"><b>Chorographer</b></a><br>
Describes any place outlined on a map from facts measured in open geospatial data, and checks every sentence against those facts before showing it.<br>
Platforms: macOS and Linux, or Windows through WSL2<br>
Technologies: <code>Python</code> <code>FastAPI</code> <code>DuckDB</code> <code>Rasterio</code> <code>Shapely</code> <code>STAC</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/chorographer/web/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/chorographer-web-dark.png"><img src="images/chorographer-web-light.png" width="64" height="64" alt="Chorographer web app"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/chorographer/web/"><b>Chorographer web app</b></a><br>
Shows Chorographer's checked description beside the map, with the evidence behind each sentence.<br>
Platforms: Web<br>
Technologies: <code>React</code> <code>TypeScript</code> <code>MapLibre GL</code> <code>Tailwind CSS</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/chorographer/api/"><picture><source media="(prefers-color-scheme: dark)" srcset="images/chorographer-api-dark.png"><img src="images/chorographer-api-light.png" width="64" height="64" alt="Chorographer API"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/chorographer/api/"><b>Chorographer API</b></a><br>
Offers Chorographer's checked descriptions over HTTP, under a versioned OpenAPI contract.<br>
Platforms: Any HTTP client: iOS and Android apps, web apps, scripts and the command line<br>
Technologies: <code>Python</code> <code>FastAPI</code> <code>Pydantic</code> <code>OpenAPI</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://github.com/ChrisMahlke/doppelganger"><picture><source media="(prefers-color-scheme: dark)" srcset="images/doppelganger-dark.png"><img src="images/doppelganger-light.png" width="64" height="64" alt="Demographic Doppelgänger"></picture></a></td>
<td valign="top"><a href="https://github.com/ChrisMahlke/doppelganger"><b>Demographic Doppelgänger</b></a><br>
Finds any U.S. ZIP code's demographic twin elsewhere in the country and shows both on a map, built for the Google Cloud Run Hackathon.<br>
Platforms: Web, on Google Cloud Run<br>
Technologies: <code>React</code> <code>TypeScript</code> <code>Google Maps Platform</code> <code>Gemini</code> <code>Material UI</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://github.com/ChrisMahlke/doppelganger-engine"><picture><source media="(prefers-color-scheme: dark)" srcset="images/doppelganger-engine-dark.png"><img src="images/doppelganger-engine-light.png" width="64" height="64" alt="Doppelgänger Engine"></picture></a></td>
<td valign="top"><a href="https://github.com/ChrisMahlke/doppelganger-engine"><b>Doppelgänger Engine</b></a><br>
The private service behind Demographic Doppelgänger, which fetches Census data, asks Gemini for matching ZIP codes and caches the results in Firestore.<br>
Platforms: Google Cloud Run<br>
Technologies: <code>Python</code> <code>Flask</code> <code>Gemini</code> <code>Firestore</code> <code>Docker</code></td>
</tr>
<tr>
<td width="90" valign="top"><a href="https://github.com/ChrisMahlke/api-gateway-spec"><picture><source media="(prefers-color-scheme: dark)" srcset="images/api-gateway-spec-dark.png"><img src="images/api-gateway-spec-light.png" width="64" height="64" alt="API Gateway spec"></picture></a></td>
<td valign="top"><a href="https://github.com/ChrisMahlke/api-gateway-spec"><b>API Gateway spec</b></a><br>
The OpenAPI 2.0 spec for the API Gateway that checks API keys and routes requests to the Doppelgänger Engine.<br>
Platforms: Google Cloud API Gateway<br>
Technologies: <code>OpenAPI 2.0</code> <code>IAM</code> <code>API keys</code> <code>Cloud Run</code></td>
</tr>
</table>

<br>

## Writing

- [Building A Location Application Without A Map](https://medium.com/@cmahlke/building-a-location-application-without-a-map-215ef8c56601), Medium, May 2026
- [Engineering Local-First AI: A Blueprint for Native iOS LLM Runtimes](https://medium.com/@cmahlke/engineering-local-first-ai-a-blueprint-for-native-ios-llm-runtimes-8c568dc71317), Medium, May 2026
