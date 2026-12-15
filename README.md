# gmt352-final-project
# Post-Fire Surface Runoff & Flood Early Warning Geospatial System

## 1. Project Overview & UN Sustainable Development Goals (SDGs)
This project designs and implements a spatial database and geospatial engineering workflow for monitoring post-fire surface runoff and flash-flood risk in Mediterranean basins.
- **SDG 11 (Sustainable Cities and Communities — Target 11.5):** Reducing casualties and economic losses caused by water-related disasters.
- **SDG 13 (Climate Action — Target 13.1):** Strengthening resilience and adaptive capacity to climate-related hazards.
- **SDG 15 (Life on Land — Target 15.3):** Monitoring post-wildfire land degradation and prioritizing watershed restoration.

## 2. Legal and Ethical Considerations
- **Data Privacy (KVKK / GDPR):** High-resolution UAV/field imagery is masked to exclude personal data or private property identifiers; spatial analysis is aggregated at the sub-basin and cadastral parcel level.
- **Data Licensing & Attribution:** Open geospatial datasets (DEM, satellite burn severity indices, meteorological records) are used in compliance with open-data licenses (Copernicus, USGS) with full provenance metadata.
- **Algorithmic Accountability:** Flood risk thresholds explicitly report sensor uncertainty to prevent false-positive evacuation alerts or underserved rural areas.

## 3. Mini-World Definition & System Requirements
The mini-world models a wildfire-affected watershed where topographic parameters (DEM slope), burn severity (dNBR), hydrometeorological sensor streams, and spatial risk alerts interact.

### Functional & Spatial Requirements
1. Store vector geometries (`Polygon`, `Point`) in a standardized CRS (`EPSG:32636` / `EPSG:4326`) with spatial indexing.
2. Link wildfire burn perimeters and severity scores to hydrologically delineated sub-basins.
3. Ingest time-series rainfall and runoff measurements from field sensor stations.
4. Automatically generate and track risk alerts when rainfall/runoff exceeds burn-severity-adjusted thresholds.
5. Support at least 5 analytical and spatial SQL queries for decision-making.

## 4. Stakeholders (Actors)
- **Geomatics / GIS Engineer:** Integrates DEM, satellite burn severity, and UAV layers; maintains spatial schemas and hydrological parameters.
- **Disaster Management Coordinator (AFAD / Municipality):** Queries high-risk sub-basins and manages active flood alerts.
- **Forestry Specialist:** Evaluates post-fire erosion hotspots for reforestation planning.
- **Hydrometeorological Sensor Network (External System):** Pushes automated rainfall and discharge observations into the database.

## 5. System Architecture & Diagrams (W2)
- `/diagrams/er_diagram.png` — Entity-Relationship Diagram (6 entities: `SubBasin`, `FireEvent`, `SensorStation`, `Observation`, `RiskAlert`, `Stakeholder`)
- `/diagrams/use_case_diagram.png` — UML Use-Case Diagram
- `/diagrams/sequence_diagram.png` — UML Sequence Diagram (Sensor ingestion to alert generation)
- `/diagrams/state_machine_diagram.png` — UML State-Machine Diagram (`RiskAlert` lifecycle)

## 6. Database Realisation & Queries (W3 — Upcoming)
- `/sql/schema.sql` — DDL table definitions and spatial constraints
- `/sql/seed_data.sql` — Real-life dataset subset + ≥200 synthetic records
- `/sql/queries.sql` — 5+ spatial and analytical SQL queries
