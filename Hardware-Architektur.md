```mermaid
graph LR
    S1(["mmWave Sensor 1"]) -->|"Sensordaten"| RPI["Raspberry Pi"]
    S2(["mmWave Sensor 2"]) -->|"Sensordaten"| RPI
    RPI -->|"WLAN"| AP{"Access Point\n(Linksys WRT1900ACS)"}
    AP -->|"Netzwerk"| BE

    subgraph DOCKER["Docker Environment"]
        BE[["Backend Server"]]
        DB[("InfluxDB")]
        FE[["Frontend Server"]]
        BE -->|"Schreibt/Liest"| DB
        BE -->|"API"| FE
    end
```