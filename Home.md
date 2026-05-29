# Welcome to the official wiki of the OccuPi project!

### Project Goal

OccuPi is a privacy-respecting occupancy monitoring platform that uses mmWave radar to determine how many people are present in a room — without capturing any personal data.

A Texas Instruments IWR6843AOP radar sensor detects movement and position, a Raspberry Pi processes the raw point cloud using DBSCAN clustering and derives an anonymized headcount, and the result is forwarded in real time to the backend via STOMP over WebSocket. The Spring Boot backend stores each measurement as a time-series entry in InfluxDB 3 and exposes a REST API for the frontend. The React/Vite frontend provides a live dashboard, room management, and analytics including Grafana-powered visualizations.


### Team

| Name | Mail | Weitere Links |
| :--- | :--- | :--- |
| **Elhan Salaji** | [![HdM Mail](https://img.shields.io/badge/HdM-es171@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:es171@hdm-stuttgart.de)<br>[![Gmail](https://img.shields.io/badge/Gmail-elhan.salaji2001@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:elhan.salaji2001@gmail.com) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/elhan-salaji-92525b283) |
| **Jan Kammerer** | [![HdM Mail](https://img.shields.io/badge/HdM-jk305@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:jk305@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jan-christian-kammerer-a51280363/) |
| **Robin Philippi** | [![HdM Mail](https://img.shields.io/badge/HdM-rp038@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:rp038@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/robin-philippi-8569a8336?utm_source=share_via&utm_content=profile&utm_medium=member_ios)|
| **Thu Duong** | [![HdM Mail](https://img.shields.io/badge/HdM-td057@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:td057@hdm-stuttgart.de) | |
| **Rafail Borowski**| [![HdM Mail](https://img.shields.io/badge/HdM-rb103@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:rb103@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rafail-borowski-4a52b4347/) |

