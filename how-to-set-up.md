# Installation Instruction

### Linux, MacOS, Windows
Please have Node 8.0.0+, NPM, and FFMPEG installed. Once you have those setup, run `npm install` in project directory. This will install all the project dependencies for you. To start the application, run `npm start`. It will compile the project and run the application on port 8080. Application will be visible at [http://localhost:8080/](http://localhost:8080/).

### MYSQL Database
A bash script for running a Docker with MYSQL using the officially maintained Docker image is in mysql-docker.

Run with `sh mysql-docker/start-mysql-docker.sh`.
 
It creates an initial testing database `testdb` in the mounted folder. See [database.js](https://github.com/codycoombes/VideoChat/blob/master/src/model/database.js) for a sample connection.

### Docker
Docker is a great alternative to Vagrant. This will let you set up a Docker Container instead of running a separate virtual machine. Please install Docker at https://www.docker.com/ Run the script below to build and run Docker Container. Application will be visible at http://localhost:8080

Run with `sh start.sh`. This will build the Docker Containers for MySQL and the main project.