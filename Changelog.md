<h3>Latest updates</h3>
<ul>
<li><b>In development</b>: Xarray support which will enable the use of any input data at any time frequency.
<br />
<br />

<li><b>28.03.2021</b>: <b>Updated sea-ice and major refactoring</b>
<ul><li>M2R has been heavily refactored to make the code more readable, which is part of a larger rewriting of the code. 
</li></ul>
<ul><li>Fixed a bug in how sea-ice thickness and concentration is interpolated. Current code correctly interpolates and saves the sea-ice variables to file. 
</li></ul>
<br />

<li><b>22.07.2020</b>: <a href="https://github.com/trondkr/ERA5-ROMS" target="_blank"> atmospheric forcing toolbox </a> 
for generating <a href="https://www.ecmwf.int/en/forecasts/datasets/reanalysis-datasets/era5" target="_blank"> ERA5 </a>  forcing for ROMS to be used together with <b>models2roms</b>). 
This makes it easy to generate high temporal (hourly) and spatial (0.25x0.25) atmospheric forcing for any grid. The toolbox downloads and converts all ERA5 atmospheric variables
into the proper units and names as required by ROMS. The new atmospheric forcing requires the time variables for all atmospheric variables to be changed to  <code>ocean_time</code> in the <code>varinfo.dat</code> file Using one time unit across ROMS makes it less prone to errors.
</li>
<br />

<li><b>03.09.2019</b>:Added option to use <a href="http://dsrs.atmos.umd.edu/DATA/soda3.3.2/REGRIDED/ocean/" target="_blank"> SODA3 5 day averages</a> as forcing files (<b>SODA3_5DAY</b>). This provides a great opportunity to generate forcing that contains much higher temporal resolution compared to the usual monthly forcing fields. To use this option, define 
        <ul>
                <li><code>self.oceanindatatype = 'SODA3_5DAY'</code></li>
                <li><code>self.timefrequencyofinputdata = "5days"</code>(used in method: createlistofdays)</li>
        </ul>
</li>
<br />       

 
<li><b>30.04.2019</b>:Fixed progressbar options for Python 3.7</li>
<br />
<li><b>15.04.2019</b>:Added `LDFLAG` option in `compile.py` for compiling Fortran files using f2py on Python3.7</li>
<br />
<li><b>13.03.2019</b>: Model2roms has been refactored and the code is now easier to read. Added support for interpolating and writing BGC (biogeochemistry) data to the BRY, CLIM, and INIT files. The BGC currently only supports NorESM BGC data as input and the output format (variable names, units) is intended to be used as input to the ERSEM model.</li>
<br />
<li><b>05.09.2018</b>: Model2roms has been refactored and improved in the following way: we now use an object to store all of the configurations (configM2R.py), the run script has been improved (runM2R.py), supports SODA3 and GLORYS2V4 as forcing inputfiles, and severeal minor bugs has been fixed. Support for using Earth System Modeling Framework as the default interpolation method. This allows the input data to be on any kind of grid structure (e.g. irregular) as long as geographical information such as longitude and latitude of grid cells are available. The implementation uses the Python interface to ESMF which can be found here: <a href="https://www.earthsystemcog.org/projects/esmpy/" target="_blank">www.earthsystemcog.org/projects/esmpy/</a>. Using ESMF significantly increases the speed of the interpolation. As an example, interpolating one variable (e.g. temperature distribution) from a global irregular grid to a local non-rectangular grid of size 1250x789, at 70 different depth levels, takes 3 seconds on a Mac Laptop Pro. Additional information as to how to install ESMF and ESMPy from source on Mac OSX is available <a href="http://www.trondkristiansen.com/?page_id=1302" target="_blank">www.trondkristiansen.com/</a>. For most people, installing using Anaconda would be the best option:

    ```bash
    conda create -n model2roms`
    conda config --add channels conda-forge
    conda activate model2roms
    conda install esmpy netcdf4 progressbar
    ```
<br />