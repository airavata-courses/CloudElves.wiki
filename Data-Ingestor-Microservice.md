### About : 
- The Data Ingestor microservice will fetch data from [Nexrad's AWS S3 Bucket](https://s3.amazonaws.com/noaa-nexrad-level2/index.html) according to the user's query.
- It will then validate the query and download first four scans of the specified hour of the date.
- Downloads the desired data, and plots it accordingly and downloads the plot in the server side file system.
- Below is the visual of the service: 

![Diagram](https://github.com/airavata-courses/CloudElves/blob/project_1/feature_ingestor/ayush/documents/dataIngestor.drawio%20(1).png)