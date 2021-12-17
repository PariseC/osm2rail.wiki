The General Modeling Network Specification ([GMNS](https://github.com/zephyr-data-specs/GMNS)) defines a common human and machine readable format for sharing routable road network files. It is designed to be used in multi-modal static and dynamic transportation planning and operations models.

To fully utilize open data sources from OSM, OSM2Rail extracts most of fields related to railway infrastructure. The output csv files are using an extended version of the base GMNS formation by adding many rail-related attributes. In this preliminary version, we will call the extended format as GMNS-rail, and we expect other community members to contribute in standardizing such data specifications for broader applications of rail operations and management.

***


* node.csv

| Field   | Type | Notes |
|----|----|----|
|  name            | str      | GMNS |
|  node_id         | int      | GMNS |
|  x_coord         | double   | GMNS |
|  y_coord         | double   | GMNS |
|  osm_node_id     | int      | GMNS |
|  geometry        | Geometry | GMNS |
|  railway         | str      | GMNS |
|  level_crossing  | str      | GMNS |
|  access          | istr     | GMNS |
|  description     | str      | GMNS |

* link.csv

| Field   | Type | Notes |
|----|----|----|
|  name            | str      | GMNS |
|  link_id         | int      | GMNS |
|  osm_way_id         | double   | GMNS |
|  from_node_id         | double   | GMNS |
|  to_node_id     | int      | GMNS |
|  link_type_name        | Geometry | GMNS |
|  length         | str      | GMNS |
|  geometry  | str      | GMNS |
|  lanes          | istr     | GMNS |
|  capacity     | str      | GMNS |
|  free_speed     | str      | GMNS |
|  electrified     | str      | GMNS |
|  frequency     | str      | GMNS |
|  highspeed     | str      | GMNS |
|  maxspeed_designed     | str      | GMNS |
|  passenger_lines     | str      | GMNS |
|  railway_ctcs     | str      | GMNS |
|  railway_traffic_mode     | str      | GMNS |
|  railway_traffic_mode     | str      | GMNS |
|  railway_traffic_mode     | str      | GMNS |

