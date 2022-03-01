# Running Jmeter script

jmeter -t <script-path> -n

this will create jmeter.log in the same directory where you run the script

# creating report
before running the below command, create an empty output folder

jmeter -g <log file> -o <Path to output folder>

# References

creating reports - https://jmeter.apache.org/usermanual/generating-dashboard.html