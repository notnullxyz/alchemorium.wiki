# Features

The Alchemorium project is continuously evolving, with features being developed and added as resources and conditions allow. Below is a detailed overview of the completed and planned features.

## Completed Features

1. **Interface: LCD (16-character/2-line)**
   - **Description**: Provides a simple user interface for displaying key information.
   - **Purpose**: Allows users to view real-time data and system status without needing a separate device.
   - **Example**: Displaying current temperature and pressure readings from sensors.

2. **Network: Wireless network connectivity**
   - **Description**: Enables the device to connect to Wi-Fi networks for data transmission and remote access.
   - **Purpose**: Facilitates remote monitoring and control, as well as integration with other networked devices.
   - **Example**: Sending sensor data to a cloud server for storage and analysis.

3. **Time: Real-time clock backed**
   - **Description**: Maintains accurate timekeeping even when the device is powered off.
   - **Purpose**: Essential for timestamping data and scheduling tasks.
   - **Example**: Logging environmental data with precise timestamps for later analysis.

4. **Time: NTP (Network Time Protocol) synchronization**
   - **Description**: Synchronizes the device's clock with global time servers.
   - **Purpose**: Ensures the device maintains accurate time, critical for data logging and task scheduling.
   - **Example**: Automatically adjusting the clock to account for daylight saving time changes.

5. **Sensors: Temperature (Bosch BMP280)**
   - **Description**: Measures ambient temperature using a Bosch BMP280 sensor.
   - **Purpose**: Provides crucial data for environmental monitoring and analysis.
   - **Example**: Tracking temperature changes to study weather patterns or control HVAC systems.

6. **Sensors: Barometric pressure (Bosch BMP280)**
   - **Description**: Measures atmospheric pressure using a Bosch BMP280 sensor.
   - **Purpose**: Helps predict weather changes and monitor environmental conditions.
   - **Example**: Detecting pressure drops that could indicate an approaching storm.

## Planned/Under Development Features

1. **Interface: Web UI**
   - **Description**: A web-based interface for remote monitoring and control.
   - **Purpose**: Provides a user-friendly platform for accessing device data and settings from any web browser.
   - **Example**: Viewing real-time sensor data and configuring device settings from a smartphone or computer.

2. **Sky/Cloud Sensing**
   - **Description**: Detects sunny, cloudy, or foggy conditions using RGB/blue ratio or spectrum analysis.
   - **Purpose**: Enhances environmental monitoring capabilities by assessing sky conditions.
   - **Example**: Automatically adjusting greenhouse lighting based on detected sunlight levels.

3. **Precipitation/Surface Moisture Detection**
   - **Description**: Monitors rainfall and surface moisture levels.
   - **Purpose**: Provides data for irrigation management and flood prevention.
   - **Example**: Triggering alerts when surface moisture exceeds set thresholds.

4. **Humidity: Environmental humidity sensing**
   - **Description**: Measures ambient humidity levels.
   - **Purpose**: Important for climate control and agricultural applications.
   - **Example**: Monitoring humidity to optimize greenhouse conditions for plant growth.

5. **Water Flow/Leak Detection/Cut-off**
   - **Description**: Detects and responds to water flow and leaks.
   - **Purpose**: Prevents water waste and damage by detecting leaks and controlling flow.
   - **Example**: Automatically shutting off water supply when a leak is detected.

6. **Smoke Detection**
   - **Description**: Monitors for smoke to enhance safety.
   - **Purpose**: Provides early warning of fire hazards.
   - **Example**: Triggering alarms or notifications when smoke is detected.

7. **External/Remote Sensors: Environmental monitoring**
   - **Description**: Supports additional sensors for comprehensive monitoring.
   - **Purpose**: Expands the system's monitoring capabilities beyond built-in sensors.
   - **Example**: Connecting remote soil moisture sensors to monitor agricultural fields.

8. **Predator/Intruder Detection**
   - **Description**: Detects movement using passive infrared or microwave sensors.
   - **Purpose**: Enhances security by identifying potential threats.
   - **Example**: Activating lights or alarms when intruders are detected near a property.

9. **CO2/O2 Measurements: Greenhouse/safety monitoring**
   - **Description**: Measures carbon dioxide and oxygen levels.
   - **Purpose**: Ensures safe and optimal conditions in greenhouses and other environments.
   - **Example**: Adjusting ventilation to maintain safe CO2 levels in a greenhouse.

10. **Methane/Alcohol/CO Detection**
    - **Description**: Detects hazardous gases for safety applications.
    - **Purpose**: Provides early warning of gas leaks in storage areas.
    - **Example**: Triggering ventilation systems when methane levels rise above safe limits.

11. **Air Quality Monitoring**
    - **Description**: Assesses air quality by measuring various pollutants.
    - **Purpose**: Supports health and safety by monitoring air quality.
    - **Example**: Providing alerts when air quality deteriorates due to increased pollutants.

12. **External Device Controls**
    - **Description**: Operates devices like pumps and fans using relays or PWM.
    - **Purpose**: Automates control of external devices based on sensor data.
    - **Example**: Activating greenhouse fans when temperature exceeds set limits.

13. **Liquid (Tank) Level Monitoring**
    - **Description**: Monitors liquid levels for integration with flow and device controls.
    - **Purpose**: Ensures efficient use and management of liquid resources.
    - **Example**: Automatically refilling a water tank when levels drop below a threshold.

14. **Dosing**
    - **Description**: Controls water amendments using pumps and flow measurements.
    - **Purpose**: Automates dosing for water quality control.
    - **Example**: Delivering precise amounts of nutrients to hydroponic systems.

15. **Data Logging/Data Export**
    - **Description**: Records and exports data for analysis.
    - **Purpose**: Provides historical data for research and decision-making.
    - **Example**: Exporting temperature and humidity data for climate analysis.

16. **Calibration and Filtering for Sensors**
    - **Description**: Enhances accuracy of lower-end sensors.
    - **Purpose**: Improves data quality and sensor reliability.
    - **Example**: Applying calibration algorithms to temperature sensors for accurate readings.

17. **API Connectivity for PWS Use**
    - **Description**: Connects to APIs for personal weather station integration.
    - **Purpose**: Enhances data sharing and integration with existing weather networks.
    - **Example**: Uploading local weather data to online platforms for public access.

18. **OTA Updates: Remote/Over-the-air firmware updating**
    - **Description**: Allows firmware updates to be applied remotely.
    - **Purpose**: Simplifies maintenance and ensures devices are up-to-date.
    - **Example**: Pushing security patches and feature updates to deployed devices in the field.
