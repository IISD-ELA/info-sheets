# Lake Sampling and Field Observations: Physical Limnology information Sheet
**Authors:** Ken Sandilands; Paul Fafard  
**Last Updated:**  2026-12-23 by chay-iisd-ela

## Contents
- [Background](#background)
- [Data Dictionary](#data-dictionary)
  * [Column Definitions Table](#column-definitions-table)
- [Collection Methods](#collection-methods)
  * [Current Sampling Methods (as of 2017)](#current-sampling-methods--as-of-2017-)
    + [Conditions at time of sampling](#conditions-at-time-of-sampling)
    + [Water observations](#water-observations)
  * [Historical Sampling Methods (pre-2017)](historical-sampling-methods-pre-2017)
- [References](#references)


## Background

This info sheet describes the methods used at the IISD Experimental Lakes Area (IISD-ELA) for the following dataset:
* **"Field observations" a.k.a. "lim obs"** (secchi depth, water colour, epilimnion depth, and other characteristics). The data dictionary in this info sheet corresponds to the data table for this field obs dataset.

The field observations dataset is collected while on the boat on the lake, and at the same time as various other datasets and water samples. The intention is for the various datasets to be more comparable for scientific purposes. Those related datasets are:
* **Profiles** (temperature, oxygen, conductivity, and other parameters - via sondes like RBRs and YSIs or other methods) — there is a separate info sheet for this dataset, but this is collected at the same time and there is a close overlap between the profiles and field observations datasets. Profiles are used to calculate epilimnion, metalimnion, hypolimnion, and thermocline values.
* **PAR profiles and Kd** — PAR profiles are collected at the same time as the field observations, temp/O2/etc profiles, and water samples for chem and phyto, but do not have raw/calculated values connected with the field obs data, like the profiles datasets do, except that PAR profiles determine the sampling range for metalimnion samples. Kd values are calculated from the PAR profiles.
* **Chemistry** and **Phytoplankton** - Water samples are collected at the same time, and methods are described in the "lake-sampling" info sheet (integrated layer samples and discrete profiles). The chemistry and phytoplankton info sheets each have additional useful information as well.
* **Zooplankton** - Water samples are collected at the same time, but differ from the sampling methods used for chemistry and phytoplankton. See the separate zooplankton info sheet for details.

## Data Dictionary

As noted in the background section above, this data dictionary applies only to the **field observations dataset** table, but other aspects of this info sheet apply to other datasets as well.

### Column Definitions Table

| **column name (alphabetical)** | **data type** | **unit** | **definition** |
|---|---|---|---|
| account | character varying | N/A | Username of IISD-ELA staff who added or most recently edited the data record in the postgres master database. This may be generated through bulk loads or manually updated as records are edited individually. |
| air_temp_c | numeric | degrees celsius | Temperature in degrees celsius, of air. |
| chem_profile_done | character varying | N/A | Whether or not an extra profile was taken for the same location on the same day for chemistry profile sampling. |
| cloud_cover_10 | numeric | N/A | Subjective cloud cover estimation by the observer on a scale of 0 to 10 (10 being 100% cloud cover). |
| collected_by | character varying | N/A | Initials for primary person who collected the sample or data in the field (i.e. who did the field work), or the name of the crew that collected the data (e.g., 'hydrolim crew'). |
| collection_authority_userid | character varying | N/A | The userid of the person who is the authority or manager over the record. Often this is different from who was in the field collecting the data. This is usually similar (though not confirmed directly connected) with the current data owner specified in the ref dataset table. An example of a collection authority: for much of HydroLiM data the collection authority used to be Ken Beaty but was then Ken Sandilands for more recent records, and now Paul Fafard for the most recent records. The name is typically listed as last name and first initial, e.g., SandilandsK. |
| comments | character varying | N/A | Remarks about the record or its collection. |
| dataset_code | character varying | N/A | A three-character code made up of upper-case letters and numbers unique for each dataset in ref_dataset. Should always start with a letter and may or may not end with a number. Used as a short consistent abbreviation for the dataset, whereas dataset_name is longer and may be changed and refined over time. |
| dataset_name | character varying | N/A | Name of the dataset from ref_dataset, which is a collection of data to which several individual data records (rows) belong. This is mainly used within IISD-ELA to define groups of data across different research fields but can also serve as a descriptive contextual definition within and outside of IISD-ELA data users. Internal database users should compare "dataset" against "data type" which is a broader category of classification. |
| date | date | N/A | Date of sampling in Central Time and ISO format (YYYY-MM-DD). |
| gear_type_code | character varying | N/A | A three-digit code that refers to a specific gear type, typically starting with two capital letters and ending with one number. |
| gear_type_desc | character varying | N/A | A short description of the type of gear (equipment used for sampling or surveying). |
| method_sample_code | character varying | N/A | A short and unique code associated with a description of a method of sampling for data (i.e., how the physical sample was collected in the field). |
| method_sample_desc | character varying | N/A | A short description of the method used to sample the data (collect the data, in a field or lab environment). |
| monitoring_location_name | character varying | N/A | Name of sampled or surveyed geographic location at the IISD Experimental Lakes Area field site. The name consists of: <location> or <location sublocation> or <location sublocation station>. Location is typically the lake number (each lake is named with a number, representing the lake's geographical watershed), sublocation typically specifies LA for "lake" (or a basin, e.g. NB - north basin, or other), and station is usually CB ("centre buoy" - at about the deepest point of the lake). Some names do not have all three parts since a broader area is in question (e.g. for bathymetry, the entire lake, not just the centre buoy). |
| profile_id | character varying | N/A | The ID for the profile that has been used to make the thermocline (plan_therm_depth) calculations. It is usually based on monitoring_location_name and date, but may include other distinguishing text as needed, to uniquely identify each profile (e.g. for extra or redone profiles, where they are kept in addition to the original profile, for specific scenarios). |
| project_name | character varying | N/A | A name for a project that the data record is associated with (e.g. FOReSt). |
| sample_num | character varying | N/A | For profiles done for chemistry profile sampling, this is a unique key in the format YYYYMMDD_XXX where XXX represents the chemistry sample ID. For recently updated records, this is most likely null. |
| secchi_depth | numeric | metres | The depth at which the observer can no longer see the different quadrants of the Secchi disk, which is lowered into the water on the shaded side of the boat to measure water transparency. |
| time | character varying | N/A | Time of field sampling in 24 hour and Central Time format (HH:MM). |
| update_date | date | N/A | Date the record in the IISD-ELA Postgres Master Database table was most recently uploaded or modified. |
| version | numeric | N/A | The version number for a row of data is 1 when it is first added to a table, and increments by 1 every time the row is updated. |
| water_colour_dominant | character varying | N/A | The apparent dominant color of the white quadrants of the Secchi disk at 1/2 the Secchi depth. For example, for blue-green, green is the dominant color described as having a hint of blue. |
| water_colour_secondary | character varying | N/A | Descriptor for the apparent dominant color of the white quadrants of the Secchi disk at 1/2 the Secchi depth. For example, for blue-green, blue is the descriptive secondary color, and green is the dominant color described as having a hint of blue. |
| wave_height_lower | integer | centimetres | Trough height, in centimeters, for water wave. |
| wave_height_range | integer | centimetres | Water wave height, in centimeters, calculated by subtracting lower height from upper height. |
| wave_height_upper | integer | centimetres | Crest height, in centimeters, for water wave. |
| wind_direction | character varying | N/A | Wind direction determined by pointing a compass arrow into the wind and recorded in relation to the 4 cardinal points (N, NE, ENE). |
| wind_present | boolean | N/A | Whether wind was present (TRUE) or not (FALSE). Corresponds to the other wind parameters (should only be FALSE if speed was null or 0, and direction was null). |
| wind_speed_lower_km_h | numeric | kilometres per hour | The minimum wind speed, in kilometres per hour, measured over a thirty-second period. |
| wind_speed_upper_km_h | numeric | kilometres per hour | The maximum wind speed, in kilometers per hour, measured over a thirty-second period. |
| year | double precision | N/A | Year that the sample was taken, in Central Time and in YYYY format. |

## Collection Methods

Field observations have been made using various types of equipment over the years, though the observation variables themselves have remained consistent or have been added-to. Below are the field observations and sampling protocols used over the span of the program.

**Field Observations:**
* Date and time (of observations and collecting samples)
* Air temperature (°C)
* Wind speed upper/lower and direction (km/h and cardinal direction)
* Cloud cover (tenths of sky)
* Wave height upper/lower (cm)
* Secchi depth (m)
* Water colour (secondary and dominant)
* Epilimnion depth (m) - field, calculated, and false (if present)
* Thermocline depth (m)

### Current Sampling Methods (as of 2017)

#### Conditions at time of sampling

*<u>Air Temperature</u>*

Air temperature is recorded in degrees (º) Celsius measured with a Kestrel 2000 anemometer in the same manner as for measuring wind speed.

*<u>Wind Speed</u>*

Wind speed is measured (in km/h) with a small hand-held Kestrel 2000 anemometer. The observer faces the direction the wind is coming from, holds the anemometer out at arms length, and observes the range of wind speeds over a ~ 30 second period. Wind direction is then determined using a compass (pointing the compass arrow into the wind) and is recorded in relation to the 4 cardinal points (e.g. N, NE, ENE), rather than degrees.

*<u>Cloud Cover</u>*

Cloud cover is estimated by the observer. The entire sky is surveyed, and cloud cover is estimated from a scale of 0 to 10 (10 being 100% cloud cover). This observation is subjective, especially when thin clouds such as cirrus, cirrostratus, or cirrocumulus are present where some sunlight still penetrates.

*<u>Wave Height</u>*

Wave height is an estimate of relative wave height on the lake surface, from trough to crest. Wave height is recorded within the following categories: 0 (calm), 1-5 cm, 5-10 cm etc.

#### Water observations

*<u>Secchi Depth</u>*

Secchi depth is a measure of water transparency. The Secchi depth is taken by lowering the Secchi disk into the water on the shaded side of the boat until the observer can no longer see the different quadrants of the disk. The disk is then slowly brought back up in the water column until it is just visible. The depth at which this occurs is recorded to the nearest shallowest 0.25 m increment. The observer should not be wearing sunglasses for this procedure.

*<u>Water Colour</u>*

The apparent colour of the white quadrants of the Secchi disk at ½ the Secchi depth is recorded as the water colour. Water colour data has two components, the second component is the main colour of the water observed, and the first component either describes the intensity of that colour (light, dark) or describes other colours which are also present. For example, "blue-green" is mostly a green hue with a hint of blue, vs. "green-blue" which is mostly blue with a hint of green.

### Historical Sampling Methods (pre-2017)

So far any information for historical sampling methods (pre-2017) has not been compiled. As of writing, we need to explore if this information is available, and work to add it here.

## References

Cruikshank, D.R. 1994. Temperature profiles and Secchi transparency for 23 lakes in the Experimental Lakes Area, 1988-1993. Can. Data. Rep. Fish. Aquat. Sci. **911**:x+157p.
