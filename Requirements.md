## Functional Requirements
* The system shall detect the number of people present in a room.
* The Raspberry Pi shall receive raw point cloud data from the sensor and identify individual persons.
* The Raspberry Pi shall send the current person count to the backend at regular intervals.
* The backend shall store all occupancy data with timestamps for time-series analysis.
* The frontend shall display the current room occupancy in real-time.
* The Raspberry Pi shall buffer occupancy data locally if the backend is unreachable and send it once the connection is restored.
* For now, the system shall support one room but it should be easy to expand and add more rooms in future.
* man rafa

## Technical Requirements 
* The system shall use a Raspberry Pi 5 (16GB) as the edge computing device.
* Each integrated room shall be equipped with a TI IWR6843AOPEVM mmWave radar sensor, with the option to add a second sensor per room to improve accuracy.
* Sensor data shall be processed locally on the Raspberry Pi using Python 3.11+ with the pymmWave library.
* People detection shall be performed on the Raspberry Pi using DBSCAN clustering (scikit-learn) on the received point cloud data.
* Only processed and anonymized numerical occupancy data (person count + timestamp + room ID) shall be transmitted over the network to the backend.
* The backend shall be implemented using Spring Boot (Java) and provide a RESTful API for data access.
* The frontend application shall retrieve occupancy data via the backend API and display real-time status and historical charts.
* All communication between system components shall be secured using encrypted protocols (e.g., HTTPS or MQTT over TLS).
* The system shall comply with GDPR by not storing raw sensor data or personally identifiable information.
* All source code shall be versioned and maintained using GitHub.
* The system architecture shall be modular and scalable to support additional rooms and sensors in the future.

## Non-Functional Requirements
* The architecture should be maintainable and extensible in long term. (Maintainability)
* TBA (Performance)
* The interface should be intuitive and user-friendly.(Usability)
