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