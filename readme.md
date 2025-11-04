# IoT Database Schema

## Overview
This database is designed for an IoT system that stores device information, sensors, sensor data, and alerts.

## Tables
- **devices**: stores IoT device information
- **sensors**: defines sensors attached to devices
- **sensor_data**: stores time-stamped readings from sensors
- **locations**: stores device installation locations

## Relationships
- One location → many devices
- One device → many sensors
- One sensor → many sensor_data records 
