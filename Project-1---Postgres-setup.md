## pull docker image
docker pull postgres

## run the docker container
docker run --name elves-postgres -p 5432:5432 -e POSTGRES_PASSWORD=cloudelves -d postgres