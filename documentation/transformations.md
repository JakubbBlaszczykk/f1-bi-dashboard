# Data Preprocessing and Transformation

## Overview

Before creating the analytical model in Power BI, the Formula 1 dataset was cleaned and transformed in Power Query to improve data consistency, simplify the relational structure, and optimize dashboard performance. The preprocessing stage focused on removing unnecessary attributes, correcting data types, handling inconsistent values, and preparing the dataset for relational modelling and analytical calculations.

The transformations were performed individually for each imported table to maintain a clean and modular data structure.

---

# Imported Tables

The following tables were imported into Power BI:

* circuits
* constructors
* constructor_standings
* driver_standings
* drivers
* lap_times
* pit_stops
* qualifying
* races
* results
* seasons
* status

---

# General Transformations

Several preprocessing operations were applied consistently across the dataset:

* Removal of unnecessary columns;
* Standardization of data types;
* Simplification of tables for analytical purposes;
* Elimination of redundant attributes;
* Handling of inconsistent or missing values;
* Validation of identifier columns used for relationships.

Identifier fields such as raceId, driverId, constructorId, and statusId were standardized as integer values to ensure proper relationship creation inside Power BI.

Date-related attributes were converted to date format, while numerical performance metrics such as points were converted to decimal format where necessary.

---

# Table-Specific Transformations

## circuits

The following transformations were applied:

* Removed the url column;
* Preserved geographical and descriptive attributes;
* Converted latitude and longitude attributes to decimal values where possible.

Remaining columns:

* circuitId
* circuitRef
* name
* location
* country
* lat
* lng
* alt

---

## constructors

The constructors table was simplified by removing unnecessary web-related information.

Transformations:

* Removed the url column.

Remaining columns:

* constructorId
* constructorRef
* name
* nationality

---

## drivers

The drivers table required preprocessing related to inconsistent values in the driver number attribute.

Transformations:

* Removed the url column;
* Preserved demographic and identification attributes;
* Retained the number column as text due to the presence of non-numeric values such as '\N'.

Remaining columns:

* driverId
* driverRef
* number
* code
* forename
* surname
* dob
* nationality

---

## races

The races table originally contained multiple timestamp attributes related to practice sessions and qualifying events. These attributes were not necessary for the analytical objectives of the dashboard and were removed to simplify the data model.

Transformations:

* Removed URL-related attributes;
* Removed practice and qualifying timestamp columns;
* Preserved race identifiers and core race information.

Remaining columns:

* raceId
* year
* round
* circuitId
* name
* date

---

## results

The results table was selected as the central fact table of the analytical model.

Transformations:

* Removed redundant and non-essential columns;
* Preserved core performance metrics and relationship identifiers;
* Replaced '\N' values in the position column with 'DNF' to improve readability and preserve business meaning.

Remaining columns:

* resultId
* raceId
* driverId
* constructorId
* grid
* position
* points
* laps
* statusId

The position column was preserved as text because some races contained non-numeric finishing values associated with retirements and unfinished races.

---

## qualifying

The qualifying table was simplified to preserve only analytical attributes related to starting grid performance.

Transformations:

* Removed timing columns q1, q2, and q3;
* Removed unnecessary numeric attributes.

Remaining columns:

* qualifyId
* raceId
* driverId
* constructorId
* position

---

## pit_stops

The pit stop table was simplified to retain only performance-related numerical attributes.

Transformations:

* Removed textual duration and timestamp attributes;
* Preserved millisecond values for numerical analysis.

Remaining columns:

* raceId
* driverId
* stop
* lap
* milliseconds

The milliseconds attribute was preserved because it enables aggregation, statistical calculations, and performance comparisons.

---

## lap_times

The lap_times table was cleaned to support lap consistency and race pace analysis.

Transformations:

* Removed textual time representations;
* Preserved lap-by-lap numerical metrics.

Remaining columns:

* raceId
* driverId
* lap
* position
* milliseconds

---

## driver_standings

The driver standings table was simplified to retain championship-related indicators.

Transformations:

* Removed textual ranking attributes;
* Removed redundant wins column.

Remaining columns:

* driverStandingsId
* raceId
* driverId
* points
* position

---

## constructor_standings

The constructor standings table underwent similar simplifications.

Transformations:

* Removed textual ranking attributes;
* Removed redundant wins column.

Remaining columns:

* constructorStandingsId
* raceId
* constructorId
* points
* position

---

## seasons

The seasons table was simplified for filtering and temporal analysis purposes.

Transformations:

* Removed the url column.

Remaining columns:

* year

---

## status

The status table was preserved without modifications because it supports race outcome analysis and DNF identification.

Remaining columns:

* statusId
* status

---

# Handling Missing and Inconsistent Values

Several tables contained inconsistent placeholder values represented as '\N'. These values were handled selectively depending on the analytical meaning of the attribute.

Examples:

* results.position: '\N' values replaced with 'DNF';
* drivers.number preserved as text due to inconsistent formatting.

This approach preserved analytical consistency while improving dashboard readability and avoiding data type conversion errors.

---

# Preprocessing Objectives

The preprocessing stage aimed to achieve the following objectives:

* Improve model readability;
* Reduce unnecessary complexity;
* Ensure relational consistency;
* Optimize dashboard performance;
* Support DAX calculations and Python-based analytics;
* Prepare the dataset for interactive Business Intelligence visualizations.

The resulting dataset structure provides a clean and efficient foundation for relational modelling, dashboard creation, and advanced analytical functionalities inside Power BI.
