# Running Jmeter script

jmeter -t script-path -n

this will create jmeter.log in the same directory where you run the script

# creating report
before running the below command, create an empty output folder

jmeter -g log file -o Path to output folder

# References

creating reports - https://jmeter.apache.org/usermanual/generating-dashboard.html

# Creating kubernetes clusters

--> Downloaded minikube and made use of the browser UI

--> To create a .yml file for each of the service, we need the docker image's URL.

--> Generate the docker image URL by pushing the container's image to docker hub.

--> Made the repository public, added a tag for each of the docker image for easy access.

--> Created a kubernetes resource workload for each service, added the service name, the docker image URL (generated from docker hub), the number of pods, and then generated .yml file.

# Test cases:

1) 10 users requesting data.

2) 20 users requesting data.

Requests fail after certain downloads and a couple of plots.
There could be a possibility of reasons - 

a) When the entire application is running, each container has a restricted memory size. While giving multiple requests, it is possible that the when the files are being downloaded, the container memory is filled up quickly. As soon as the container memory is full, the container crashes, since it cannot hold more downloaded data. This causes some requests to fail.

b) At some point in time, sometimes the requests have restrictions itself, the SDK that we are using (NexradAWS), may not allow so many concurrent multiple requests. This could also be a possibility of the downloads failing itself rather than the container memory issue.

Our plan is to solve this problem by using a queueing service, where all the requests are streamlined and processed one after the other. For the container memory, there is a possibility where we can delete the old data that has not been looked up for a while.
