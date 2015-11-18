**LapsoCarte** is a web platform to visualize and interact with temporal and spatial referenced data. It is build over a simple data storage structure which enable a flexible and problem agnostic representation.

## Dimensions
Data is stored, indexed, retrieved and explored in a generic four dimensional way:

- **How**: Main grouping level to differentiate between data types or alternatives. *Hows* are represented as strings.
- **What**: Secondary grouping level to differentiate between data sets. *Whats* are represented as strings.
- **When**: Temporal dimension. *Whens* are enumerable and sortable elements, represented as integers.
- **Where**: Spatial dimension. *Wheres* are geometries represented as points, lines, polylines or polygons.

## Client and Server Logic
The front-end provides an intuitive interface to explore data through a slider for the *when* or temporal dimension and a map for the *where* or spatial dimension. In the front-end data exploration follows an hierarchical structure: *How*, *What*, *When*, *Where*.

The back-end retrieves data and compute descriptive statistics from a Postgres database. The server logic depends on a given database structure of two tables:
 - **Main data table**: This table has five columns, one for each dimension plus the data itself. The primary key is compound key of the four dimensions.
 - **Geometries table**: This table is used to normalize the geometries data.

By design the database is in *third normal form* for data and dimensions. Normalization is enforced on geometries' features but not necessarily on geometries' properties.

## Drivers
*LapsoCarte* relies on a given data structure. To support