The General Modeling Network Specification ([GMNS](https://github.com/zephyr-data-specs/GMNS)) defines a common human and machine readable format for sharing routable road network files. It is designed to be used in multi-modal static and dynamic transportation planning and operations models.

To fully utilize open data sources from OSM, OSM2Rail extracts most of fields related to railway infrastructure. The output csv files are using an extended version of the base GMNS formation by adding many rail-related attributes. In this preliminary version, we will call the extended format as GMNS-rail, and we expect other community members to contribute in standardizing such data specifications for broader applications of rail operations and management.

***


* node.csv

| Field   | Type | Notes |
|:----:|:----:|:----:|
|  name            | str      | GMNS |
|  node_id         | int      | GMNS |
|  x_coord         | double   | GMNS |
|  y_coord         | double   | GMNS |
|  osm_node_id     | int      | GMNS |
|  geometry        | Geometry | GMNS |
|  railway         | str      | Extended |
|  level_crossing  | str      | Extended |
|  access          | str      | Extended |
|  description     | str      | Extended |

* link.csv

| Field   | Type | Notes |
|:----:|:----:|:----:|
|  name                     | str      | GMNS |
|  link_id                  | int      | GMNS |
|  osm_way_id               | int      | GMNS |
|  from_node_id             | int      | GMNS |
|  to_node_id               | int      | GMNS |
|  link_type_name           | str      | GMNS |
|  length                   | double   | GMNS |
|  geometry                 | Geometry | GMNS |
|  lanes                    | int      | GMNS |
|  capacity                 | int      | GMNS |
|  free_speed               | float    | GMNS |
|  electrified              | str      | Extended |
|  frequency                | int      | Extended |
|  highspeed                | bool     | Extended |
|  maxspeed_designed        | float    | Extended |
|  passenger_lines          | str      | Extended |
|  railway_ctcs             | str      | Extended |
|  railway_traffic_mode     | str      | Extended |
|  start_date               | datetime | Extended |
|  usage                    | str      | Extended |
|  voltage                  | float    | Extended |
|  gauge                    | str      | Extended |
|  service                  | str      | Extended |

* poi.csv

| Field   | Type | Notes |
|:----:|:----:|:----:|
|  name        | str      | GMNS |
|  poi_id      | int      | GMNS |
|  osm_way_id  | int      | GMNS |
|  building    | str      | GMNS |
|  amenity     | str      | GMNS |
|  area        | double   | GMNS |
|  centroid    | Geometry | GMNS |
|  geometry    | Geometry | GMNS |
