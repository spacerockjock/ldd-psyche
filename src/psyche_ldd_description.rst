=========================================================
Psyche Mission Local Data Dictionary Description Document
=========================================================

| **Version:** 0.1 (draft)
| **Revision Date:** 19 Mar 2024


Revision Log:
-------------
14 Feb 2022, 0.0 (draft), ECisneros
   Intial creation of the LDD description document, for preflight
   peer review of Psyche bundles.
18 Mar 2024, 0.3 (draft), ECisneros
   Enumerated the nineteen defined values for mission phase; added orbit_numner;
   added release_numner; added spacecraft clock start/stop; added spacecraft 
   corrected clock start/stop; added spacecraft clock partition; added 
   spacecraft fsw dictionary version; added spacecraft actve flight computer.

Description:
------------

The Psyche Mission Local Data Dictionary, also refered to as the Psyche mission
dictionary, was developed to capture PDS4 classes specific to the the
Psyche Mission. Development started in 2022, based on the 1.17.0 PDS4
Information Model. 

**Mission-wide Classes:**

The following ten (10) classes are defined for the Psyche Mission, within the LDD.

The mission_phase_name records the enumerated value corresponding to a discrete
span of time within the mission, as denoted by the enumerated tag. The will 
correspond to the the time period when a data product was acquired and downlinked.

The orbit_number records the orbit number, during orbital operations, on which this
data product was recorded.

The release_number records the bundle release number, an integer value that is
incremented by one (1), each time a delivery for this bundle (or collection) is 
made to the PDS.

The spacecraft_clock_start records the spacecraft clock (SCLK) start time for
this data product. Conversion from SCLK to other time units can be performed
using NAIF chronos command and the appropriate set of mission NAIF kernels.

The spacecraft_clock_stop records the spacecraft clock (SCLK) stop time for
this data product. Conversion from SCLK to other time units can be performed
using NAIF chronos command and the appropriate set of mission NAIF kernels.

The spacecraft_clock_start_corrected records the corrected spacecraft clock start
value, usually performed by the GDS after data is downlinked.

The spacecraft_clock_stop_corrected records the corrected spacecraft clock stop 
value, usually performed by the GDS after data is downlinked.

The spacecraft_clock_partition records if the spacecraft clock has been reset, such
that a spacecraft clock (SCLK) may be duplicated in recorded telemetry or acquired
data products. Value usually starts at zero (0) and is incremented by one (1) for
every clock reset. This value is unaffected by routine clock adjustements during
flight operations, to correct for small clock drifts.

The spacecraft_fsw_dictionary_version records the string value of the flight
software (fsw) dictionary in use by the mission during data acquisition and
downlink.

The spacecraft_active_flight_computer records which of the spacecrafts Primary
Compute Elements (PCE) was active during data acquistion. This is an
enumerated value, being either the character A or character B. The character A
denotes the "primary" pce and the character B denote the "backup" pce.

**Instrument Specific Classes:**

There are currently no instrument specific classes defined in this LDD.
