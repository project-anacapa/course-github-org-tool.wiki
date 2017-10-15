# Setting up Local Development Enviornment with Docker
 1. Install docker on your machine
    - https://docs.docker.com/engine/installation/
 2. Clone the course-github-org-tool
```sh
git clone git@github.com:project-anacapa/course-github-org-tool.git
```
 3. Create a .env file in the root of the directory course-github-org-tool (see the .env.sample file + directions at https://github.com/project-anacapa/course-github-org-tool/blob/master/README.md on how to do this).
 4. cd into the source directory and run the following sequence of commands
```sh
docker-compose build
docker-compose up
```
 5. Wait for those commands to finish printing output, then open a new terminal when things seem calm and setup the database with the following commands
```sh
docker-compose run web rake db:create 
docker-compose run web rake db:migrate
```
 6. You are done. Now docker will take care of your dependencies and you will have time to sleep at night.

## Starting up, Shutting down, and updating the service under docker

 - To *start* the service run `sh docker-compose up` when in the root of your source directory.
 - To *stop* the service run `sh docker-compose stop` when in the root of your source directory.
     - NOTE: never stop the service by sending ctrl+c or signal exit, this causes the application to exit in a bad state. If you should make this mistake deleting the ./tmp directory in the anacapa source folder should clear that bad state out.
  - To *destroy* the service run `sh docker-compose rm` when in the root of your source directory.
  - If you make changes to the Gemfile or the Compose file to try out some different configurations, you will need to rebuild. Some changes will require only docker-compose up --build, but a full rebuild requires a re-run of docker-compose run web bundle install to sync changes in the Gemfile.lock to the host, followed by docker-compose up --build. (source: https://docs.docker.com/compose/rails/#rebuild-the-application)



# Setting up a test instance of course-github-org-tool

See instructions at: <https://github.com/project-anacapa/course-github-org-tool/blob/master/README.md>

# Setup test instance of Jenkins

See instructions at: <https://github.com/project-anacapa/anacapa-jenkins-lib>