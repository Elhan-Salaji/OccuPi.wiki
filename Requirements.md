## Functional Requirements
* TBA

## Technical Requirements 
* The system shall use a Raspberry Pi (Model 4 or newer) as the edge computing device.
* Each room shall be equipped with either LiDAR sensors or thermal cameras, preferably two per room to improve accuracy.
* Sensor data shall be processed locally on the Raspberry Pi using edge computing.
* Only processed and anonymized numerical occupancy data shall be transmitted over the network to the backend system.
* The backend shall store occupancy data in a database and provide a RESTful API for data access.
* The frontend application shall retrieve occupancy data via the backend API and display real-time status and historical charts.
* All communication between system components shall be secured using encrypted protocols (e.g., HTTPS or MQTT over TLS).
* The system shall comply with GDPR by not storing raw sensor data or personally identifiable information.
* All source code shall be versioned and maintained using GitHub.
* The system architecture shall be modular and scalable to support additional rooms and sensors in the future.

## Non-Functional Requirements
* The architecture should be maintainable and extensible in long term. (Maintainability)
* TBA (Performance)
* The interface should be intuitive and user-friendly.(Usability)
