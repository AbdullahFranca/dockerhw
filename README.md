This is my Final Docker Projectt

how i built it:

docker build - dockerhw:v1 .     - as menioned we need 2 version this is the first
docker run -d --name dockerhwc -p 8081:80 dockerhw:v1   -- i put -d so it runs in the bg and use port 8081 cuz 8080 was already allocated

output:
http://localhost:8081


V2 is the same i just changed the html a little before i built it i removed the prev container using

docker stop dockerhwc and docker rm dockerhwc 

then docker build -t dockerhw:v2 .
docker run -d --name dockerhwc -p 8081:80 dockerhw:v2

in the docker file i used a ngnix image and used a WORKDIR cuz thats what i always used eveen thought we didnt mention it i think and then obv COPY .. so we can copy the files to the workdir

dockerignore:

it ignored files like .git README screenshots and yeah thats it
