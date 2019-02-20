# PROTRACTOR
**IMPORTANT: **
* Install protractor ( https://www.protractortest.org/#/ )
* Don't try it in folder protractor, or it won't work.
* Guest network

### Clone datas from GitHub
1. open console:
2. git clone --branch Protractor https://github.com/AtosReferenzApplikation/docker-container.git
3. Go to main folder
4. npm install (optional if you have troubles: npm audit fix)

### Connect to database
1. switch to folder "main folder"\cassandra
2. docker-machine start (if you don't use Docker yet)
3. docker-compose up
4. Go to Oracle VM Virtualbox 
5. Close default and raise RAM of default (min. 2 GB / default if you don't use specific)

### xxx (für kafka,nginx,spring...)
1. Open new console:
2. docker-compose up 

### Perform test:
1. Go to folder "Angular"
2. webdriver-manager start

4. cmd:
Go to "main folder"\angular
command "ng e2e"


TRAVIS CI:
Open new repository: https://github.com/new
Go on local to main folder which file you want run on travis
Run main folder with GIT BASH
$ git clone --single-branch --branch BRANCH https://github.com/AtosReferenzApplikation/docker-container.git
Go to cloned folder
******optional******
git remote -v
git remote rm XXX (origin/destination)
********************
$ git remote add destination https://github.com/USERNAME/BRANCH.git
$ git push -u destination BRANCH
(https://github.com/AtosReferenzApplikation/docker-container.git)
Go to Website https://travis-ci.com/OWNER/REPOSITORY NAME 
(https://travis-ci.com/AtosReferenzApplikation/docker-container)



DOCKER (It doesn't work yet and will be updated)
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