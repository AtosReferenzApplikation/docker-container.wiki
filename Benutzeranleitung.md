# Documentation

## PROTRACTOR
### Requirements
* Install protractor ( https://www.protractortest.org/#/ )
* Don't try it in folder protractor, or it won't work.
* Guest network

### Clone datas from GitHub
1. Open console:
2. git clone --branch Protractor https://github.com/AtosReferenzApplikation/docker-container.git

### Aggregates the output of each container for Cassandra
1. Switch to folder cassandra
2. docker-machine start (if you don't use Docker yet)
3. Go to Oracle VM Virtualbox 
4. Close default, raise RAM of default and start default without GUI (min. 2 GB / default if you don't use specific)
5. docker-compose up (It will run without end)

### Aggregates the output of each container for Kafka, nginx, Spring etc.
1. Go to folder "SpringClass" (open new console)
2. Gradle build (later you can use "Gradle build --no-build-cache --rerun-tasks" to save cache)
3. Go back to main folder (cd ..)
4. docker-compose up
 
### Start Webdriver-Manager
1. Go to folder "Angular" (open new console)
2. npm install -g webdriver-manager
3. webdriver-manager start (It will run without end)

### Perform test:
1. Go to folder "Angular" (open new console)
2. npm install 
(If you get feedback to perform "npm audit fix", then do it)
3. ng e2e


## TRAVIS CI:
1. Open new repository: https://github.com/new
2. Go on local to main folder which file you want run on travis
3. Run main folder with GIT BASH
4. $ git clone --single-branch --branch BRANCH https://github.com/AtosReferenzApplikation/docker-container.git
5. Go to cloned folder
6. git remote -v (optional: Delete origin/destination: git remote rm XXX (origin/destination)
7. $ git remote add destination https://github.com/USERNAME/BRANCH.git
8. $ git push -u destination BRANCH (https://github.com/AtosReferenzApplikation/docker-container.git)
9. Go to Website https://travis-ci.com/OWNER/REPOSITORY NAME (https://travis-ci.com/AtosReferenzApplikation/docker-container)



## DOCKER **(It doesn't work yet and will be updated)**
-> CODE YOUR APP 
-> WRITE DOCKERFILE 
-> CREATE IMAGES defined at DOCKERFILE 
-> DEFINE SERVICE by writing (docker-compose.yml)
-> RUN CONTAINER
-> TEST YOUR APP OR MICROSERVICE
-> PUSH OR CONTINUE DEVELOPING

docker build --tag=friendlyhello . (Build up app/container)
docker run -p 4000:80 (Run app/container)
docker container ls (List app/container)
docker container stop XXX (ID of app/container)