# Resources

External references for the sensor, plus the project's own links. For terms and acronyms, see the [Glossary](Glossary).

## Project

- [Repository](https://github.com/Elhan-Salaji/OccuPi)
- [Issue tracker](https://github.com/Elhan-Salaji/OccuPi/issues)
- [Production app](https://occupi.mi.hdm-stuttgart.de) (HdM network or VPN)

## In-repository documentation

The wiki explains the system; these files carry the operational detail next to the code they describe.

| File | Contents |
| :--- | :--- |
| [`README.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/README.md) | Quick start, configuration reference, known gaps |
| [`CONTRIBUTING.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/CONTRIBUTING.md) | The workflow and branching rules in short form |
| [`CHANGELOG.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/CHANGELOG.md) | Notable changes per version, Keep a Changelog format |
| [`docs/adr/`](https://github.com/Elhan-Salaji/OccuPi/tree/develop/docs/adr) | The numbered architecture decision records |
| [`backend/docs/decisions.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/backend/docs/decisions.md) | Backend-internal decisions, such as the package cut |
| [`raspberry/docs/`](https://github.com/Elhan-Salaji/OccuPi/tree/develop/raspberry/docs) | Hardware, radar physics, the TLV data format, the chirp config line by line, and the mounting decision |
| [`docker/README.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/docker/README.md) | The two stacks and the InfluxDB limits both work around |
| [`docker/local/README.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/docker/local/README.md) | The local stack, in German |
| [`docker/server/README.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/docker/server/README.md) | The server stack and its bootstrap, in German |
| [`deploy/README.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/deploy/README.md) | Auto-deploy and the demo data seed |

## Sensor (Texas Instruments)

- [IWR6843AOPEVM User's Guide](https://www.ti.com/lit/ug/swru546e/swru546e.pdf?ts=1775957781354&ref_url=https%253A%252F%252Fwww.ti.com%252Ftool%252FIWR6843AOPEVM)
- [mmWave SDK User's Guide](https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/1023/7801.mmwave_5F00_sdk_5F00_user_5F00_guide.pdf)
- [People-tracking reference example (IWRL6432)](https://dev.ti.com/tirex/explore/content/radar_toolbox_4_00_00_05/source/ti/examples/Industrial_and_Personal_Electronics/People_Tracking/IWRL6432_People_Tracking/docs/IWRL6432_people_tracking_user_guide.html)
