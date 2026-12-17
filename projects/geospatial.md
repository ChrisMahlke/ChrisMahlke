[← Chris Mahlke](https://github.com/ChrisMahlke)

# Geospatial Intelligence & Software Architecture

Spatial analytics, demographic analysis, cloud architecture and data-driven application development.

<table>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/chorographer/web/"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/chorographer-web-dark.png"><img src="../images/chorographer-web-light.png" width="64" height="64" alt="Chorographer web app"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/chorographer/web/"><b>Chorographer web app</b></a><br>
Shows Chorographer's checked description beside the map, with the evidence behind each sentence.<br>
<sub>Web</sub><br>
<sub>React, TypeScript, MapLibre GL, Tailwind CSS</sub></td>
</tr>
<tr><td colspan="2"></td></tr>
<tr>
<td width="90" valign="top"><a href="https://chrismahlke.github.io/chorographer/api/"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/chorographer-api-dark.png"><img src="../images/chorographer-api-light.png" width="64" height="64" alt="Chorographer API"></picture></a></td>
<td valign="top"><a href="https://chrismahlke.github.io/chorographer/api/"><b>Chorographer API</b></a><br>
Offers Chorographer's checked descriptions over HTTP, under a versioned OpenAPI contract.<br>
<sub>Any HTTP client: iOS and Android apps, web apps, scripts and the command line</sub><br>
<sub>Python, FastAPI, Pydantic, OpenAPI</sub></td>
</tr>
<tr><td colspan="2"></td></tr>
<tr>
<td width="90" valign="top"><a href="https://github.com/ChrisMahlke/doppelganger"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/doppelganger-dark.png"><img src="../images/doppelganger-light.png" width="64" height="64" alt="Demographic Doppelgänger"></picture></a></td>
<td valign="top"><a href="https://github.com/ChrisMahlke/doppelganger"><b>Demographic Doppelgänger</b></a><br>
Finds any U.S. ZIP code's demographic twin elsewhere in the country and shows both on a map, built for the Google Cloud Run Hackathon.<br>
<sub>Web, on Google Cloud Run</sub><br>
<sub>React, TypeScript, Google Maps Platform, Gemini, Material UI</sub></td>
</tr>
<tr><td colspan="2"></td></tr>
<tr>
<td width="90" valign="top"><a href="https://github.com/ChrisMahlke/doppelganger-engine"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/doppelganger-engine-dark.png"><img src="../images/doppelganger-engine-light.png" width="64" height="64" alt="Doppelgänger Engine"></picture></a></td>
<td valign="top"><a href="https://github.com/ChrisMahlke/doppelganger-engine"><b>Doppelgänger Engine</b></a><br>
The private service behind Demographic Doppelgänger, which fetches Census data, asks Gemini for matching ZIP codes and caches the results in Firestore.<br>
<sub>Google Cloud Run</sub><br>
<sub>Python, Flask, Gemini, Firestore, Docker</sub></td>
</tr>
<tr><td colspan="2"></td></tr>
<tr>
<td width="90" valign="top"><a href="https://github.com/ChrisMahlke/api-gateway-spec"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/api-gateway-spec-dark.png"><img src="../images/api-gateway-spec-light.png" width="64" height="64" alt="API Gateway spec"></picture></a></td>
<td valign="top"><a href="https://github.com/ChrisMahlke/api-gateway-spec"><b>API Gateway spec</b></a><br>
The OpenAPI 2.0 spec for the API Gateway that checks API keys and routes requests to the Doppelgänger Engine.<br>
<sub>Google Cloud API Gateway</sub><br>
<sub>OpenAPI 2.0, IAM, API keys, Cloud Run</sub></td>
</tr>
</table>

<br>

[← Artificial Intelligence & Agentic Systems](ai.md)
