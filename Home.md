# Welcome to the LiteGIS Wiki!

LiteGIS is a modern, full-stack Geographic Information System (GIS) built with React, Leaflet, and Express. It allows you to draw, analyze, and manage spatial data with a sleek, glassmorphic user interface.

## Recently Added Features
*   **Heavy Rain Run-off Simulation:** Simulate and visualize water flow accumulation during heavy rain based on real-world elevation data (Mapzen Terrarium RGB tiles) and live precipitation data from the Open-Meteo API.
*   **Light & Dark Mode:** Fully cohesive Light and Dark modes. The application UI and map tiles (OSM for Light, Carto Dark Matter for Dark) synchronize automatically to match your chosen aesthetic.

## Other Core Features
- **Interactive Mapping:** Draw Points, Lines, and Polygons.
- **Layer Management:** Sidebar to toggle visibility, edit colors, and name features.
- **Routing & Navigation:** Real-world driving routes via OSRM.
- **Real-time Geolocation:** "Locate Me" to jump to your GPS position.
- **Spatial Analysis:** Analytics dashboard, hexbin density mapping, spatial buffering, and 3D elevation profiling.
- **Data Export & Import:** GeoJSON/KML support.
- **AI Chat Assistant:** Built-in LLM interface (Ollama).

---

## Future Milestones (Roadmap)

### 1. High-Res Map Export (Reporting) 📸
*   **Description:** Fully implement the "Export to Image" button on the map.
*   **Goal:** Allow users to instantly download a high-resolution PNG of their map—complete with custom polygons, elevation profiles, and flood zones—perfect for dropping into presentations or reports.

### 2. Cloud Deployment ☁️
*   **Description:** Deploy the Dockerized application to the live internet.
*   **Goal:** Host the backend and frontend on a cloud hosting service (like Render, Fly.io, or Railway) so the app can be accessed globally from any device, including mobile phones.

### 3. Layer Styling & Management 🎨
*   **Description:** Enhance the Properties Drawer to allow manual styling and visibility toggling.
*   **Goal:** Allow users to change the fill color, border color, adjust opacity, and toggle specific layers on/off (e.g., temporarily hide a flood zone to see the satellite imagery underneath).

### 4. Progressive Web App (Offline Mode) 📱
*   **Description:** Convert the frontend into an installable PWA with service workers.
*   **Goal:** Allow users to click "Install to Home Screen" on their phone for an app-like experience. Cache map tiles and drawn features to enable basic viewing and location tracking even without cellular service in the field.
