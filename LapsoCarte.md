# Introduction
A common characteristic in urban planning modeling is its temporal-spatial dimension. Researches of multiple disciplines use different tools and approaches to build and run different kinds of models. Systems dynamics, cellular automata and agent based models are implemented both in plain programming languages like Python or Java, and domain specific tools like Vensim, NetLogo or AnyLogic among others.

Model's results visualization often requires a manual data export and transformation process or is limited by the visualizations provided by the used tools. It is common to find a grow number of model-specific visualizations sharing the same *time juxtaposing* ([Bach et al. 2014](https://hal.inria.fr/hal-01006140)) representation for temporal-spatial data.

## Background
[Berenjkoub et al. (2015)](http://www.cs.uh.edu/docs/cosc/technical-reports/2015/15_01.pdf) proposed a web-based tool to analyze the longitudinal transportation data of Great Britain. The application process the data of routes and frequencies published by the *Great Britain Transport Authority* and represents it in an interactive web application, with a map in the center for the *spatial dimension* and two sliders in the top for the *temporal dimension*. The application provides specific filters for the represented data and a plot view in the bottom:

|![berenjkoub_et_al_2015](images/berenjkoub_et_al_2015.png)|
|:-:|
| Graphical User Interface (Berenjkoub et al. 2015) |

[Emberger, Pfaffenbichler y Riedl (2010)](http://dx.doi.org/10.4113/jom.2010.1079) developed a web representation for the results of the *Metropolitan Activity Relocation Simulator*. ANIMAP provides a set of maps to explore the spatial dimension and a slider to navigate in the temporal dimension. It uses a choropleth function to represent variables data in the maps and bar graphs to support data exploration. There is a data table with a filter to inspect granular data:

|![emberger_pfaffenbichler_riedl_2010](images/emberger_pfaffenbichler_riedl_2010.png)|
|:-:|
| ANIMAP Interface (Emberger, Pfaffenbichler y Riedl 2010) |

## Contribution
Since the nature of the results and its expected representation is essentially the same across models, *LapsoCarte* proposes a generic data representation coupled with a case-specific data-level integration strategy. This approach provides a reusable code basis for result's visualization and exploration. The web-based nature of *LapsoCarte* provides an ease and platform-independent access to the model results representation.

# Data Model and Dimensions
Data is stored, indexed, retrieved and explored in a generic four dimensional schema:

- **How**: Main grouping level to differentiate between data types or alternatives. *Hows* are represented as strings.
- **What**: Secondary grouping level to differentiate between data sets. *Whats* are represented as strings.
- **When**: Temporal dimension. *Whens* are enumerable and sortable elements, represented as integers.
- **Where**: Spatial dimension. *Wheres* are geometries represented as points, lines, polylines or polygons.

## Server side data model

## Client side data model
## Drivers

# Architecture
## Controllers and Events
### Main Controllers
### Sub Controllers
## Shared Global Objects
### Compile time PROJECT object
### Run time INSTANCE object
### Data keys and Socketio Constants

# Development Cycle
## General Code Patterns
### EAFP
### Singletons
### Reusable Code
## Controllers Specialization
## Refactoring
## Libraries, Tool and Dependencies

# Usage Cycle
## Data Sources
## Driver Implementation
## Setup and Parametrization
### The PROJECT object
## Execution

# Use Cases
## Generic Schelling Model
## MARS

# Known Limitations

# Future Work

# References
- Benjamin Bach, Pierre Dragicevic, Daniel Archambault, Christophe Hurter, Sheelagh Carpendale. A Review of Temporal Data Visualizations Based on Space-Time Cube Operations. Eurographics Conference on Visualization, Jun 2014, Swansea, Wales, United Kingdom. 2014. [https://hal.inria.fr/hal-01006140]
- Marzieh Berenjkoub, Harsha Nyshadham, Zhigang Deng, Guoning Chen. A Visual Analytic System for Longitudinal Transportation Data of Great Britain. Department of Computer Science, University of Houston, Jul 2015, Houston, Texas, United States of America. [http://www.cs.uh.edu/docs/cosc/technical-reports/2015/15_01.pdf]
- Günter Emberger , Paul Pfaffenbichler & Leopold Riedl (2010) MARS meets ANIMAP: Interlinking the Model MARS with dynamic Internet Cartography, Journal of Maps, 6:1, 240-249, DOI: 10.4113/jom.2010.1079 [http://dx.doi.org/10.4113/jom.2010.1079]