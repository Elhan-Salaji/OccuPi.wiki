# Resources

External references for the sensor, plus the project's own links. For terms and acronyms, see the [Glossary](Glossary).

## Project

- [Repository](https://github.com/Elhan-Salaji/OccuPi)
- [Issue tracker](https://github.com/Elhan-Salaji/OccuPi/issues)
- [Production app](https://occupi.mi.hdm-stuttgart.de) (HdM network or VPN)

## In-repository documentation

Since #341 the repo carries one documentation file. Everything that used to sit in `docs/adr/`, `backend/docs/`, `raspberry/docs/` and the six per-directory READMEs is here in the wiki now; the operational detail moved into the root README.

| File | Contents |
| :--- | :--- |
| [`README.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/README.md) | Quick start, both Docker stacks, the real Pi, auto-deploy, the demo seed, configuration reference, known gaps |
| [`CONTRIBUTING.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/CONTRIBUTING.md) | The workflow and branching rules in short form |
| [`CHANGELOG.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/CHANGELOG.md) | Notable changes per version, Keep a Changelog format |

The decisions those deleted files held are on [Architecture Decision Records](Architecture-Decision-Records); the sensor and radar detail is on [Hardware Setup](Hardware-Setup).

## Sensor (Texas Instruments)

- [IWR6843AOPEVM User's Guide](https://www.ti.com/lit/ug/swru546e/swru546e.pdf?ts=1775957781354&ref_url=https%253A%252F%252Fwww.ti.com%252Ftool%252FIWR6843AOPEVM)
- [mmWave SDK User's Guide](https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/1023/7801.mmwave_5F00_sdk_5F00_user_5F00_guide.pdf)
- [People-tracking reference example (IWRL6432)](https://dev.ti.com/tirex/explore/content/radar_toolbox_4_00_00_05/source/ti/examples/Industrial_and_Personal_Electronics/People_Tracking/IWRL6432_People_Tracking/docs/IWRL6432_people_tracking_user_guide.html)
