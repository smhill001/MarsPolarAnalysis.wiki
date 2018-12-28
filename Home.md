Welcome to the Mars Polar Analysis wiki!

This software package is designed to plot and analyze the advance and retreat of the seasonal polar caps of Mars. As input data, it takes measurements made in WinJUPOS (or potentially other sources) along with reference observations from the literature for comparison. It creates plots of latitude of the polar caps or polar hood clouds versus the heliocentric longitude of Mars. These plots include the sub-solar latitude as a function of heliocentric longitude as a measure of insolation. 

Potential additions or improvements include the following areas:
1. General refactoring, data access, and data processing
   1. Break the seasonal coverage and polar cap retreat functions into separate modules.
   1. Standardize data retrieval from the WinJUPOS file to allow querying by solar longitude, pole, and cap/hood
   1. Averaged latitude measurements regularly binned with heliocentric longitude, e.g., every 15 or 30 deg. (Code for this exists in the work for rotational modulation of Jupiter's spectrum)
   1. Measurement of publicly available Mars images
   1. Incorporation of additional observational and model recession data from the published literature
1. Analysis of longitudinal asymmetries in cap retreat
   1. Retrieval of areocentric _longitude_ in addition to latitude of measurements.
   1. Polar plots showing latitude and longitude of measured cap edge
   1. Polar plots showing the advance and retreat of the caps as a function of areocentric latitude.
1. Mean retreat analysis and modeling
   1. Calculations of insolation including: at the sub-solar point, as a function of latitude, integrated over a Martian day, and creation of an annual Mars insolation map as a function of latitude and Ls.
   1. Calculation of polar cap area as a function of heliocentric longitude
   1. Calculation of simple models of polar cap retreat
   1. Calculation of the linear rate of recession (in deg lat, km, km**2, per day, per sol, per deg helio long)
   1. Calculation of the rate of CO2 release using a simple depth model
   1. Linear and non-linear fits (moving averages?) to recession rate