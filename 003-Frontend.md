## Status
Accepted

## Context
The application should visualize the current room occupancy of the HdM. <br> We need:

1. A reactive interface that automatically updates when new sensor data (API) arrives.
2. A fast development approach, as we are in an academic project.

## Decision
We have decided on React as the framework and Tailwind CSS for styling.

## Rationale
* **React:** Enables component-based development. Since we have many similar elements (e.g., room cards), this saves time. The community is huge, which makes troubleshooting easier.
* **Tailwind CSS:** Allows rapid prototyping directly in HTML/JSX code. Responsive design can be implemented without complex media queries.
**PWA:** React offers good support to later "install" the website as a Progressive Web App.
## Consequences
* **Positive:** Fast UI development, good performance with data updates, easy maintenance.
* **Negative:** There is a learning curve for the team (JSX syntax & Tailwind classes). A build step (e.g., with Vite) is necessary.
