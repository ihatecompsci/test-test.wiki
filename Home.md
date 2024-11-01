# City Simulation System - High-Level Overview

This simulation models the development of a city over time, based on specified configurations and rules. It includes components for managing different types of zones (residential, commercial, industrial), pollution, and an analysis tool for detailed inspection of the region.

## Major Functionality Components
- [Configuration Reader](Configuration-Reader)
- [Residential Zone](Residential-Zone)
- [Commercial Zone](Commercial-Zone)
- [Industrial Zone](Industrial-Zone)
- [Pollution System](Pollution-System)
- [Region Analyzer](Region-Analyzer)

## System Interaction
The components work together as follows: the Configuration Reader initializes the simulation, the zones develop over time based on specific rules, and the Pollution System manages pollution spread. Upon completion, the Region Analyzer provides insights for a 3x3 grid.

## System Diagram
![]([annotated-SimCity%20_Project_Design_mss0354.pdf](https://github.com/user-attachments/files/17603680/annotated-SimCity.20_Project_Design_mss0354.pdf))
