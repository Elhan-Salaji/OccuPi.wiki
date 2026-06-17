# Resources

External references for the sensor, plus the project's own links and a short glossary.

## Project

- [Repository](https://github.com/Elhan-Salaji/OccuPi)
- [Issue tracker](https://github.com/Elhan-Salaji/OccuPi/issues)
- [Production app](https://occupi.mi.hdm-stuttgart.de) (HdM network or VPN)

## Sensor (Texas Instruments)

- [IWR6843AOPEVM User's Guide](https://www.ti.com/lit/ug/swru546e/swru546e.pdf?ts=1775957781354&ref_url=https%253A%252F%252Fwww.ti.com%252Ftool%252FIWR6843AOPEVM)
- [mmWave SDK User's Guide](https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/1023/7801.mmwave_5F00_sdk_5F00_user_5F00_guide.pdf)
- [People-tracking reference example (IWRL6432)](https://dev.ti.com/tirex/explore/content/radar_toolbox_4_00_00_05/source/ti/examples/Industrial_and_Personal_Electronics/People_Tracking/IWRL6432_People_Tracking/docs/IWRL6432_people_tracking_user_guide.html)

## Glossary

| Term | Meaning |
| :--- | :--- |
| mmWave | Millimetre-wave radar; senses movement and position without a camera |
| TLV | Type-Length-Value, the binary frame format the TI sensor streams over serial |
| Chirp config | The sensor configuration file (`AOP_6m_default.cfg`) that sets the radar's profile |
| STOMP | Simple Text Oriented Messaging Protocol, used over the WebSocket for ingestion |
| JWT | JSON Web Token, the signed access token Keycloak issues |
| JWKS | JSON Web Key Set, the public keys the backend uses to verify a JWT |
| OIDC | OpenID Connect, the identity layer Keycloak speaks on top of OAuth2 |
| GHCR | GitHub Container Registry, where the built images are stored |
| LXC | Linux container; the production host runs in a Proxmox LXC |
