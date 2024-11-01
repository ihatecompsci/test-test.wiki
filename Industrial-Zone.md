# Industrial Zone

This component handles the industrial population, pollution generation, and goods production for commercial zones.

## Data Storage and Maintenance
Industrial population data is stored in arrays, and pollution is managed using a separate pollution grid that tracks spread and intensity.

## Functionality
Rules for population growth include worker availability and adjacency checks. Pollution is generated and spread each timestep, affecting the surrounding cells.
