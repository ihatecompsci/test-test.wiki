# Configuration Reader

This component reads and parses the input files necessary to set up the simulation. It initializes key parameters and checks for errors in the input.

## Data Storage and Maintenance
The configuration details are stored in structured arrays, which keep track of the simulation settings, like time steps and refresh rates. Error handling ensures all input is valid and prompts the user to retry if needed.

## Functionality
Key functions include file parsing, error checking, and initializing the region layout. The Configuration Reader handles CSV files to map the city’s grid layout.
