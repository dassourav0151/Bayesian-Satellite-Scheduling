README file for the simulated dataset named: historical_emergency_tasks.csv
============================================================

1. DATASET OVERVIEW

This is a synthetic historical dataset of Earth-observation task requests for a single-satellite dynamic scheduling problem.

Each row represents one dynamic task record.

2. DATASET SIZE

Number of task records              : 36,244
Number of historical days            : 500
Number of arrival intervals/day      : 24
Arrival interval duration            : 1 hour

The 24 arrival intervals represent:
  1  : 00:00–01:00
  2  : 01:00–02:00
  3  : 02:00–03:00
  ...
  24 : 23:00–24:00

3. DATASET CONTENTS


  task_id
      Unique identifier of the dynemic task.

  historical_day
      Index of the historical day.

  year
      Year

  day_of_year
      Day-of-year value associated with the historical day.

  month
      Month number (1–12).

  season
      Season associated with the date:
      winter, spring, summer, or autumn.

  arrival_interval
      One-hour interval in which the emergency task arrives.
      Values range from 1 to 24.

  arrival_interval_start_hour
      Starting hour of the arrival interval.

  arrival_interval_end_hour
      Ending hour of the arrival interval.

  emergency_type
      Type of emergency observation request.

  target_latitude
      Latitude of the ground target in degrees.

  target_longitude
      Longitude of the ground target in degrees.

  observation_window_hours
      Duration of the time window during which the task is
      intended to be observed.

  service_start_hour
      Start of the task's observation window.

  service_end_hour
      End of the task's observation window.

  required_observation_duration_hours
      Amount of satellite observation time required by the task.

  priority
      Priority level of the emergency task.

4. DYNAMIC TASK TYPES

The dataset contains five emergency categories:

emergency_type

  wildfire
  flood
  storm
  landslide
  other (May be previously missed pre scheduled task)

These distributions are synthetic assumptions used for simulation.

5. SEASONAL DISTRIBUTION

seasons

winter    
spring    
summer     
autumn    


6. TARGET LOCATION

Each emergency task has a target latitude and longitude based on United Kingdom.

Latitude range:
    50.78 to 57.82

Longitude range:
    -7.745455 to 1.345455

The coordinates are synthetic and provide spatial variation for the satellite-observation scheduling problem.


7. PRIORITY

Priority values range from:

    1 to 5

Priority represents the relative importance of an emergency observation.


