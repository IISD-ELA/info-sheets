# Limnology - Temperature Strings - Info Sheet
> Remember to add some notes regarding the location codes being (or not) centre buoy (LA CB).

## Data Dictionary

### Temperature Data

| **column name (alphabetical)** | **data type** | **unit** | **definition** |
|---|---|---|---|
| account | character varying | — | Username of the IISD-ELA staffmember who added or most recently edited the data record. This may be generated through bulk loads or manually updated as records are edited individually. |
| activity_depth_height_measure | numeric | see "activity_depth_height_unit" | The depth the sample was collected, measured down from the surface of the lake. For the associated unit, see "activity_depth_height_unit". |
| activity_depth_height_unit | character varying | — | The unit associated with the depth value (“activity_depth_height_measure”), e.g., “m” for metres, if the depth value was a specific numeric level. |
| activity_start_date | date | — | Date field sampling or surveying activity began (YYYY-MM-DD). |
| activity_start_time_utc_minus6 | time | — | Time at which the temperature measurement was taken (HH:MM:SS), in UTC-6 (Central Standard Time, without daylight saving time adjustments). |
| comments | character varying | — | Remarks about the record or its collection. |
| dataset_code | character varying | — | A three character code made up of upper case letters and numbers unique for each dataset in ref_dataset. Should always start with a letter and may or may not end with a number. Used as a short consistent abbreviation for the dataset, whereas dataset_name is longer and may be changed and refined over time. |
| dataset_name | character varying | — | Name of the dataset. A dataset is a collection of data to which several individual data records (rows) belong. Dataset names are useful to distinguish groups of data across different research fields and provide some descriptive context. |
| gear_type_code | character varying | — | A short code that refers to a specific gear type, typically starting with two or three capital letters and ending with one number. |
| gear_type_desc | character varying | — | A short description of the type of gear (equipment used for sampling or surveying). Corresponds directly to the gear_type_code (one description for each code). |
| method_sample_code | character varying | — | A short and unique code associated with a description of a method of sampling for data (i.e., how the physical sample was collected or measured in the field). A key to look up descriptions for codes should be included with the associated Information Sheet for the dataset in question. |
| method_sample_desc | character varying | — | A short description of the method used to sample the data (collect or measure the data, in a field or lab environment). |
| monitoring_location_name | character varying | — | SHORT DEFINITION: Name of sampled or surveyed geographic location at the IISD Experimental Lakes Area field site. LONG DEFINITION: Name of sampled or surveyed geographic location at the IISD Experimental Lakes Area field site. The name consists of codes for up to three parts: location, sublocation, and station. Location is typically the lake number (each lake is named with a number, representing the lake's geographical watershed area), sublocation typically specifies LA for "lake" (or a basin, e.g. NB for north basin, or a stream, e.g. IF for inflow, or some other code), station for a specific point (often CB for centre buoy - at about the deepest point of the lake, but several other station types exist). Sometimes the monitoring location description is provided as well as the name, to clarify the meaning. Some names do not have all three parts since a broader area is in question (e.g. for bathymetry, the entire lake, not just the centre buoy, e.g. 239 LA). |
| researcher_code | integer | — | A code that refers to a specific researcher (individual person, or group in some cases) associated with the record in question. |
| researcher_name | character varying | — | Name of a researcher (individual person, or group in some cases) associated with the record in question. |
| temp_c | numeric | °C | Instantaneous water temperature measured at the specified date, time, location, and depth. |
| update_date | date | — | Date as calendar day that the record in the IISD-ELA Postgres Master Database table was uploaded to the database or most recently modified (YYYY-MM-DD). |
| version | numeric | — | The version number for a row of data is 1 when it is first added to a table, and increments by 1 every time the row is updated.|

### Deployment Details
| **column name (alphabetical)** | **data type** | **definition** |
|---|---|---|
| collection_date | date | Date on which temperature string data was first collected from the lake (YYYY-MM-DD). |
| collection_time_utc_minus6 | time | Time at which temperature string data was first collected, in UTC-6 (Central Standard Time, without daylight saving time adjustments). |
| deployment | character varying | Identifier for the temperature string deployment, incorporating the lake number, deployment year, and season (e.g., L114_2023_summer). |
| deployment_date | date | Date on which the temperature string was deployed on the lake (YYYY-MM-DD). |
| deployment_notes | character varying | Additional information or observations associated with the deployment. |
| deployment_period | character varying | Year and season associated with the deployment (e.g., 2023_summer). |
| deployment_time_utc_minus6 | time | Time at which the temperature string was deployed, in UTC-6 (Central Standard Time, without daylight saving time adjustments). |
| deployment_year | integer | Year associated with the deployment. |