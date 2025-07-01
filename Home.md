In devops, Docker is a platform that utilizes containerization to package and deploy applications. It allows developers to bundle their
applications code,runtime,system tools,libraries,and dependencies into a single unit call tainer.
FROM alpine
You sent
RUN apk add --no-cache curl
CMD ["echo", "Hello from Docker!"]
docker build -t my-alpine-app
docker run my-alpine-app
mkdir myapp
cd myapp
is 
touch Docker-file
