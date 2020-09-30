Welcome to the stratballoon wiki!

EMIDSS-1


HFdata
This data set contains data acquired at high frequency rate, 10 samples per second, and includes data from a 9 DoF IMU (LSM9DS1) and a triaxial magnetometer (MAG3110). In XLS file, data are separated in 2 sheets, because of the huge amount of data, can’t be included in one single sheet; first part contains first 10 hours of data, where there are the most significative events of mission. HFdata contains the following fields:
time: EMIDSS-1 system time [ms], starting when system was turned on (4:05:56 local time (NM)).
Ax, Ay, Az: Acceleration (3 axis) from IMU [g]
Mx, My, Mz: Magnetic field (3 axis) from IMU (calibrated) [µT]
Gx, Gy, Gz: Angular rate (3 axis) from IMU [°/s]
Bx, By, Bz: Magnetic field (3 axis) from MAG3110 (calibrated) [µT]
NOTES (not included in CSV file): Remarks some interesting events detected

LFdata
This data set contains data acquired at low frequency rate, 1 samples every 30 seconds, and includes data from GPS, different temperature sensors, atmospheric pressure sensor (MS5803-14BA), relative humidity sensor (DHT22) and battery voltage. LFdata contains the following fields:
time: EMIDSS-1 system time [ms], starting when system was turned on (4:05:56 local time (NM)).
Latitude: Latitude reported by GPS
Longitude: Longitude reported by GPS
GPS Time: Time reported by GPS (UTC)
Altitude: Altitude reported by GPS [m]
UTC Time: UTC Time
Local Time: Local Time (New Mexico)
Vbat: Voltage from battery banks (3 battery banks in parallel, each integrated by 6 AA Energizer L91 Ultimate Lithium) [V]
Tbat: Average temperature in battery banks area, from temperature sensors around them [°C]
T1: Internal temperature from sensor (LM135) located in top of EMIDSS-1 [°C]
T2: Internal temperature from sensor (LM135) located in bottom of EMIDSS-1 [°C]
T3: Internal temperature from sensor (LM135) located on OBC [°C]
Trtd: Exterior temperature from sensor (RTD PT-100) [°C]
Patm: Atmospheric pressure from sensor (MS5803-14BA) [mBar]
Tpa: Temperature from pressure sensor [°C]
%RelHum: Relative humidity from sensor (DHT-22) [%]
Trh: Temperature from relative humidity sensor [°C]
VVelocity: Vertical velocity, calculated from GPS altitude [km/h]
NOTES (not included in CSV file): Remarks some interesting events detected
