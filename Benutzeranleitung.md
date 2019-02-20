PROTRACTOR
IMPORTANT: Don't try it in folder protractor, or it won't work.

Guest network
open cmd:
git clone --branch Protractor https://github.com/AtosReferenzApplikation/docker-container.git
npm install 
(npm audit fix)
switch to folder "main folder"\cassandra
docker-machine start (if you don't use Docker yet)
docker-compose up
Go to Oracle VM Virtualbox and raise RAM of default (min. 2 GB / default if you don't use specific)

2. cmd
Go to "main folder"
docker-compose up (für kafka,nginx,spring...)

3. cmd:
Go to "main folder"\angular
webdriver-manager start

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