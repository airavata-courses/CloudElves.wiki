# Running Jmeter script

jmeter -t script-path -n

this will create jmeter.log in the same directory where you run the script

# creating report
before running the below command, create an empty output folder

jmeter -g log file -o Path to output folder

# References

creating reports - https://jmeter.apache.org/usermanual/generating-dashboard.html

## Creating kubernetes clusters

--> Downloaded minikube and made use of the browser UI

--> To create a .yml file for each of the service, we need the docker image's URL.

--> Generate the docker image URL by pushing the container's image to docker hub.

--> Made the repository public, added a tag for each of the docker image for easy access.

--> Created a kubernetes resource workload for each service, added the service name, the docker image URL (generated from docker hub), the number of pods, and then generated .yml file.
