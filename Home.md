**LapsoCarte** is a web platform to visualize and interact with temporal and spatial referenced data. Data is stored, retrieved and explored in a generic four dimensional way:

- **How**: Main grouping level to differentiate between data types or alternatives. Hows are represented as strings.
- **What**: Secondary grouping level to differentiate between data sets. Whats are represented as strings.
- **When**: Temporal dimension. Whens are enumerable and sortable elements, represented as integers. 
- **Where**: Spatial dimension. Wheres are geometries represented as points, lines, polylines or polygons.

The front-end provides a simple and intuitive interface to explore data through a slider for the time dimension and a map for the spatial dimension. 

The back end retrieves data and compute descriptive statistics from a standardized two tables PostGIS database. The main table has five columns, one for each dimension plus the data itself. The second table is used to normalized the geometries data for performance.