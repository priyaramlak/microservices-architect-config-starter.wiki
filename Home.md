Welcome to the microservices-architect-config-starter wiki!

- 6 MICRO SERVICES
- 1 is UI application , 1 API-GATEWAY (zuul) and
- 4 are api application

-Languages used

  react js (Node- environment runtime, npm install- Build tool)

  spring boot (jre -environment runtime, mvn -build tool, mvn install)

  python (phython- environment runtime, pip install flask flask_cors- build tool)

  node js (Node- environment runtime, npm install- Build tool)

1. Write docker file for all the 6 micro service application using vs code

2. And push the changes to gihub repo

3. Then to the server where you gonna build the applications

4. The server should have docker installed

5. Clone the git repo

6. Git checkout Dockerfile

7. Go the respective folder and then start to build the docker image
   (docker build . -t ui)

8. Once build the images then run containers out of it
   (docker run -dit -p 8080:8080 ui) port number will there for each service under zuul api server gateway folder

9. Once create the container then try to access the application using the your local host Ip address and port number of the UI application
   (localhost:8090)
====================================
Going to deploy using kubernetes

1. Push the created docker images to docker hub 

2. Now write kubernetes yaml configuration file for each applications

3. Going to create deployment and service objects for all 6 microservices

4. 
3. 