# day-11
Docker :-1).docker solved majaor problem in system administrator and devolper 
1.windows machine---->devloper-->its working
2.linux machine--->system admin--->is not working  that kinds of problem solved my docker using the concept called container

3.buldle the application in container with app version and dependnacy

2).Resource utilazation:--using docker take vm and multiple container run in single vm
3).how to installed docker on virual machine


#containerazise:-  three step
1.dockerfile-->app--->depedency--->system dependancy

1.vim dockerfile

#Build Stage
FROM node:18-alpine As build
#folder of container images     
WORKDIR /app

COPY package*.json ./

RUN npm ci     #when you run this cammand all dependncy from ckage*.json ./ will be installed in container

COPY ..     #copy source code

RUN npm run build

#Deploy stage
FROM node:18-alpine As build
WORKDIR /app
COPY --from-build/app/dist ./dist

RUN npm install -g http-server

#Expose Port
EXPOSE 8080
CMD "http-server","dist","-p","8080","-c-1"
~                                             
=======================setp to save file to cloud shell=             
I->edit
hello
Esc:wq--->enter                                                                                     
~                                                  

2.create images
-->docker build -t mario-game:v1 .         (. or provide docker file path)
======================test and run successfull==============


