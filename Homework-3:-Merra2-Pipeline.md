## Merra 2 Service (implemented by Amol Sangar)
### Flow Diagram

<p align="center">
<img src="https://user-images.githubusercontent.com/41895348/162099227-12d3a851-2f09-410b-bd47-5cdaab9df73a.png" width="600" height="700" > </img>
</p>

### Detailed Explanation

- The pipeline starts with the user's request which is then broken down into multiple requests. Each request is composed of one date and one variable which is then used to access data from one of the following data sources -
  - **L1 Cache (VM)**
  - **L2 Cache (AWS S3 Bucket)**
  - **Merra2 GES DISC Earthdata**

- The gathered files are then stored on the VM before conversion into the cloud-friendly format.

- The NetCDF file can be converted into two formats based on the chosen setting -
  - **Zarr**
  - **Cloud Optimized GeoTIFF (COG)**

- The converted files are then stored in the L1 cache as well as the L2 cache.

- The converted files are then forwarded to the visualization handler to generate one of the two formats at a time - 
  - **Image (PNG)** (Time Averaged)
  - **Animation (GIF)**

- The generated graphs are then uploaded to AWS S3 Bucket.

- The final step is to delete the downloaded NetCDF files and the generated graphs but retain the converted files according to the cache policy.

---

### Data Conversion References
- http://www.atmos.albany.edu/facstaff/ktyle/atm533/core/week10/03Raster_MultipleBands.html
- https://www.earthdatascience.org/courses/use-data-open-source-python/hierarchical-data-formats-hdf/use-netcdf-in-python-xarray/
- https://docs.dea.ga.gov.au/notebooks/Frequently_used_code/Opening_GeoTIFFs_NetCDFs.html
- https://geoexamples.com/other/2019/02/08/cog-tutorial.html/

- **GDAL Error: gdal-config not found**
  - https://stackoverflow.com/questions/12141422/error-gdal-config-not-found-while-installing-r-dependent-packages-whereas-gdal

- **RuntimeError when installing rioxarray**
  - https://stackoverflow.com/questions/65236803/runtimeerror-when-installing-rioxarray