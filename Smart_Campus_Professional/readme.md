# Smart Campus — SRMU Campus Explorer

Personalized academic project prototype for Sundaram Pandey.

## What is included
- Dashboard, personal profile, student demo records, attendance sample, departments, digital library, events, facilities and local Campus Copilot.
- Interactive Three.js 3D campus explorer with orbit/zoom, top view, entrance view, reset, clickable buildings and 28 destination cards.
- SRMU reference landmarks: Main Entrance, Administrative Block, B1–B5 Academic Blocks, Central Library, Gargi Girls Hostel, Tygore Boys Hostel, sports, gym, cafeteria, seminar/auditorium, research/computer labs, medical support, parking, greenhouse/herbal garden, solar/sustainability zone, central lawn, Training & Placement Cell, AI Centre of Excellence, Innovation & Incubation Hub, agricultural fields, Polytechnic workshops, transport bay, bank/ATM support and bio-compost/energy park.
- Student and event demo entries are stored in the current browser using localStorage.

## Run
1. Extract the ZIP.
2. Open the folder in VS Code.
3. Run `index.html` with the Live Server extension (or another local web server).
4. Keep an internet connection available because Three.js and OrbitControls load from a CDN. If the CDN/WebGL is unavailable, the destination list remains available as a fallback.

## Important accuracy and project notes
- Official SRMU public pages are used for facility names and descriptions.
- The 3D scene is a **reference-based schematic model**, not an official campus map, surveyed digital twin, or exact geospatial reconstruction. Building positions, road routing, dimensions and boundary geometry are illustrative. Do not present them as measured campus facts. An official site plan, current campus map, or your own on-site photos/video are needed to align every building to its real position and appearance.
- Department and student data, attendance percentages, events and library resources are demonstration content unless explicitly described as official SRMU facts.
- Campus Copilot is a local rule-based demo, not a connected live AI service.
- This is a front-end prototype. It does not include a Java backend, database server, university ERP integration, authentication, or live student records.

## References
- SRMU Facilities: https://srmu.ac.in/facilities
- SRMU Hostel: https://srmu.ac.in/hostel
- SRMU Research Overview: https://srmu.ac.in/research-overview
- SRMU Contact / Main Campus Address: https://srmu.ac.in/contact-us
