# Residential Zone

This component manages the rules and growth of the residential population, ensuring that workers are distributed effectively to other zones.

## Data Storage and Maintenance
Population data is stored in a matrix, with adjacency lists used to track neighboring cells. Growth rules depend on the number of adjacent populated cells.

## Functionality
The logic for population growth is implemented based on specific rules, with checks for powerline adjacency and available workforce.
