# **Steps to perform to Containerize Microservices** 

### **1. Building the Gateway Service Docker Image** 

After creating the Dockerfile inside the gateway-service folder, I used the following command in the VS Code terminal to build the Docker image: 

 docker build -t gateway-service ./gateway-service 

###  **Command explanation:** 

- docker build : Builds a Docker image. 

- -t gateway-service : Assigns the name gateway-service to the image. 

- ./gateway-service : Specifies the location of the Dockerfile and application files. 

After the build was completed, I used the following command to verify the image: 

###  docker images 

- The output confirmed that the gateway-service:latest image was successfully created. 



<!-- Start of picture text -->
File EditSelection View GoRun Micro-services-task Update品�□<br>Explorer Welcome Dockerfile..Igateway-service X Dockerfile...\product-service Dockerfile...user-servicee ①<br> Open Editors Microservices > gateway-service > Dockerfile >...<br>Welcome<br>XDockerfile Microservices\gateway-service FROM ode:20-alpine# Use Node.js as the base image<br>Dockerfile Microservices\product-service<br>Dockerfile Microservices\user-service # Set the working directory<br> Micro-services-task WORKDIR /app<br> Microservices<br>田  gateway-service 9 COPY package*.json ./# Copy package.json<br>Js app.js 10<br>Daorile<br>{ package.json Problems Output Debug Console Terminal Ports powershell- Microservices + …| ×<br>product-service PS D:Wicro-services-task\Wicroservices> docker build -t gateway-service ./gateway-service<br>Js app.js => => naming to docker.io/library/gateway-service:latest 0.0s<br>Dodrile => => unpacking to docker.io/library/gateway-service:latest 3.0s<br>{) package,json pS D: Wicro-services-taskWicroservices> docker images  Info + U In Use<br> user-service IMAGE ID DISK USAGE CONTENT SIZE EXTRA<br>DockerfileJs app.js gateway-service:latest 5a59c0f4dfb4700fd66d16971cf6c45ba39d 212MB 51.3MB64 2MB30SHB<br>{} package,json hello-world:latest Se2389035332 25.9kB 9.49kB<br>mynginximage:latestmyappimage:latest 8fd14b10e2a0088d52685cce 200MB200MB 48.8MB48.5MB<br>nginx:stable-trixie-perlnginx:latest f9ea18bfa4fa9e81d98c45ae 313MB243MB 88.1MB66.7MB<br>python:3.12python:3,12-slim aa943ce4114217b9724493d9 1.62GB180MB 45.5MB438MB<br>python:3.12.15-slim-trixie a6e34c598f24 179MB 45.4MB<br>> Outline shopease-api:singleubuntu:latest f144425ff09b7fafba9ac22a 1.63GB162MB 45.6MB418MB<br>> Timeline PS D: Wicro-services-task\icroservices><br>⑧0Δ0 Ln 3, Col 9 Spaces: 4 U-T-8 CRLF {} Dockerfile 8 €-) Go Live<br>Sunny29.C QSearch ENGIN 06/12/202616:42<br><!-- End of picture text -->

### **2. Building the User Service Docker Image** 

After creating the Dockerfile inside the user-service folder, I used the following command in the VS Code terminal to build the Docker image: 

- docker build -t user-service ./user-service 

###  **Command explanation:** 

- docker build : Builds a Docker image. 

- -t user-service : Assigns the name user-service to the image. 

- ./user-service : Specifies the location of the Dockerfile and application files. 

After the build was completed, I used the following command to verify the image: 

###  docker images 

- The output confirmed that the user-service:latest image was successfully created. 



<!-- Start of picture text -->
File EditSelection View Run Micro-services-task Update08�<br>Explorer Dockerfile...gateway-service Dockerfile../product-service Dockerfile...\user-service X {} package,json<br> Open Editors Microservices > user-service > Dockerfile > ...<br>Q Dockerfile Microservices\gateway-service 2 # Use Node.js base image<br>Dockerfile Microservices\user-serviceDockerfile Microservices\product-service FROM node:20-alpine<br>{} package,json Microservices\user-service # Set working directory<br> Micro-services-task WORKDIR /app<br> Microservices<br># Copy package.json<br> gateway-service 9 COPY package*.json ./<br>Js app.js 10<br>Dockerfile<br>{ package,json Problems Output Debug Console Terminal Ports powershell- Microservices + ①  ×<br> product-service PS D:Wicro-services-task\Wicroservices> docker build -t user-service ./user-service<br>Js app.js => => unpacking to docker.io/library/user-service:latest 0.1s<br>Dockerfile PS D: Wicro-services-taskWicroservices> docker images<br>Info →In Use<br>{ package,json IMAGE ID DISK USAGE CONTENT SIZE EXTRA<br> user-service aquasec/trivy:latest 790fd66d1697 264MB 64.3MB<br>DockerfileJs app.js gateway-service:latestgolang:1.22hello-world:latest 1cf6c45ba39d5a59cθf4dfb45e2309035332 1.22GB25.9kB212MB 51.3MB9.49kB309MB<br>{ package.json myappimage:latest 080d52685cce 200MB 48.5MB<br>mynginximage:latestnginx:latest 8fd14b10e2a0f9ea18bfa4fa 200MB243MB 48.8MBG6.7B<br>python:3.12python:3.12-slimnginx:stable-trixie-per1 9e81d98c45ae17b9724493d9aa943ce41142 1.62GB31MB188MB 80.1MB45.5MB430MB<br>python:3.12.15-slim-trixie a6e34c598f24 179MB 45.4MB<br>shopease-api:single 7fafba9ac22a 1.63GB 418MB<br>ubuntu-latest £144425ff09h 162MB 45 6MR<br>> Outline user-service:latest 9497ee9a5d6c 212MB 51.3MB<br>> Timeline <S--DA:<br>②0Δ0 Ln 22, Col 1 Spaces: 4 UTF-8 CRLF {} Dockerfile 6 €-) Go Live0<br><!-- End of picture text -->

### **3. Building the Product Service Docker Image** 

After creating the Dockerfile inside the product-service folder, I used the following command in the VS Code terminal to build the Docker image: 

- docker build -t product-service ./product-service 

###  **Command explanation:** 

- docker build : Builds a Docker image. 

- -t product-service : Assigns the name product-service to the image. 

- ./product-service : Specifies the location of the Dockerfile and application files. 

After the build was completed, I used the following command to verify the image: 

   - docker images 

- The output confirmed that the product-service:latest image was successfully created. 



<!-- Start of picture text -->
Edit Selection ViewGo Run ← Micro-services-task Update 日 口<br>Explorer Dockerfile...)gateway-servic Dockerfile...product-service X Dockerfile..luser-service {) package.json<br> Open Editors Microservices > product-service  Dockerfile >...<br>Dockerfile Microservices\gateway-service<br># Use Node.js base image<br>XDockerfile Microservices\product-serviceDockerfile Microservices\user-service FROM node:20-alpine<br>{) package,json Microservices\user-service # Set working directory<br>田  Micro-services-task Microservices 7 WORKDIR /app# Copy package.json<br> gateway-service 9 COPY package*. json ./<br>sfdde sr 10<br>Dockerfile<br>{} packagejson Problems Output Debug Console Terminal Ports powershell- Microservices +… {×<br>product-service PS D:WMicro-services-taskWMicroservices> docker build -t product-service ./product-service<br>Js app.js PS D:Wicro-services-taskWicroservices> docker images<br>Dockerfile  Info +  In Use<br> user-service{} package.jsonsfdde sr gateway-service:latestaquasec/trivy:latestgolang:1.22IMAGE 790fd66d16975a59c0f4dfb4ID1cf6c45ba39d DISK USAGE1.22GB212MB264MB CONTENT SIZE51.3MB64.3MB309MB EXTRA<br>Dockerfile hello-world:latest 5e2309035332 25.9kB 9.49kB<br>myappimage:latest 080d52685cce 208MB 48.5MB<br>{} package.json mynginximage:latest 8fd14b10e2a0 208MB 48.8MB<br>nginx:latestnginx:stable-trivie-ponl 9081d08c4530f9ea18bfa4fa 243MB312MB 99.1MB66.7MB<br>product-service:latest 2bcbbfa11359 212MB 51.3MB<br>python:3.12-slimpytlkm.3.12 aa943ce4114217b9724493J9 1.626B188MB 45.5MB438MB<br>python:3.12.15-slim-trixie a6e34c598f24 179MB 45.4MB<br>shopease-api:single 7fafba9ac22a 1.63GB 418MB<br>ubuntu:latest f144425ffe9b 162MB 45.6MB<br>> Outline user-service:latest 9497ee9a5d6c 212MB 51.3MB<br>> Timeline PS D:Wicro-services-taskWicroservices><br>②0△0 Ln 22, Col 1 Spaces: 4UTF-8 CRLF {} Dockerfile §-) Go Live<br>29℃ 田 QSearch ENGIN 06/12/202616:48<br><!-- End of picture text -->

## **4. Creating Docker Compose Configuration Using YAML** 

After creating all three Docker images, I created a docker-compose.yml file to configure the services, ports and network. 

I used the following command to create and start all three containers in the background: 

 docker compose up -d 

### **5. Verify Containers running in the background or not.** 

To check whether the containers were running, I used: 

###  docker ps 

 **Result:** All three containers (User, Product and Gateway Service) were successfully created and started in the background. 



<!-- Start of picture text -->
File Edit Selection View GoRun Micro-services-task Update<br>Explorer Dockerfile...gateway-service Dockerfile \(product-service Docker-compose.yaml ×Dockerfile ..\user-service {) package,json<br> Open Editors  B  Microservices>Docker-compose.yaml<br>Q Dockerfile Microservices\gateway-serviceDockerfile Microservices\product-service 31302 services:networks:<br>XDocker-compose.yaml Microservices microservices-network:<br>Dockerfile Microservices\user-service 32 3 driver: bridge<br>{}package,json Microservices\user-service 34<br> Microservices<br>gateway-service<br>Js app.js<br>Dockerfile ProblemsOutput Debug Console Terminal Ports  powershell- Microservices +… ×<br>{} packagejson PS D: Micro-services-taskVicroservices> docker copose up -d<br> product-service<br>Js app.js Whes sn,next:<br>Dockerfile Debug this Compose error with Gordon → docker ai "help me fix this compose error"<br>PS D: Micro-services-taskWicroservices> docker compose up -d<br>{} packagejson [+] up 4/4<br> user-service √Network microservices_microservices-network Created 0.1s<br>DockerfileJs app.js √ Container gateway-service√ Container user-service√ Container product-service StartedStartedStarted 1.8s2.15<br>Docker-compose.yaml{) packagejson PS D: Micro-services-task\icroservices> docker psCONTAINER ID IMAGENAMES COMMAND CREATED STATUS PORTS<br>2afe7847ce64 gateway-service About a minute ago Up 58 seconds 0.0.0.0:3003->3003/tcp, [::]:3003->3003/tcp<br>gateway-service<br>782aedecbc06product-service"docker-entrypoint.s.."About a minute ago Up 59 seconds 0.0.0.0:3001->3001/tcp, [::]:3001->3001/tcp<br>product-service<br>> Outline 9cd132dc7a77 user-serviceuser-service "docker-entrypoint.s.." About a minute agoUp 59 seconds 0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp<br>> Timeline PS D: Micro-services-taskWicroservices><br>②0Δ0 Ln 34, Col 1 Spaces: 2 UTF-8 CRLF  {) Compose (-9 Go Live<br>29C QSearch ENG 16:52<br><!-- End of picture text -->

### **6. Verify the logs of all three services:** 

I used the following command to view the logs of all three services in real time: 

- docker compose logs -f 

- This helped me monitor the services and check for any errors while they were running. 



<!-- Start of picture text -->
Edit Selection View Go Micro-services-task Update<br>0 Explorer Dockerfile ...Igateway-service Dockerfile.../product-sevice Docker-compose.yaml × Dockerfile ...Wuser-service {) package.json<br> Open Editors Microservices >Docker-compose.yaml<br>Dockerfile Microservices\gateway-serviceDockerfile Microservices(product-service 30312 services:networks:<br>XDocker-compose.yaml Microservices 32 microservices-network:<br>Dockerfile Microservices\user-service EE driver: bridge<br>{package,json Microservices\user-service 34<br> Micro-services-task<br> Microservices<br> gateway-service<br>Js app.js<br>Dockerfile Problems Output Debug Console Terminal Ports docker -Microservices +   …  ×<br>{} package,json PS D: Micro-services-task\Microservices> docker compose up -d<br> product-service [+] up 4/4<br>Dockerfileus app.js √ Container product-service√ Container user-service√Network microservices_microservices-network CreatedStartedStarted 1.8s1.450.1s<br>{} package,json √ Container gateway-service Started 2.1s<br> user-service PS D: Wicro-services-taskWicroservices> docker ps<br>Js app.js CONTAINER ID IMAGENAMES COMMAND CREATED STATUS PORTS<br>Dockerfile 2afe7847ce64 gateway-service "docker-entrypoint.s..." About a minute ago Up 58 seconds 0.0.0.0:3003->3003/tcp,[::]:3003->3003/tcp<br>{} package.json gateway-service<br>Docker-compose.yaml 782aedecbc06 product-service "docker-entrypoint.s..." About a minute ago Up 59 seconds 0.0.0.0:3001->3001/tcp,[::]:3001->3001/tcp<br>product-service<br>9cd132dc7a77 Up 59 seconds 0.0.0.0:3000->3000/tcp,[::]:3000->3000/tcp<br>user-service<br>PS D: Micro-services-taskWicroservices> docker compose logs -f<br>user-service User service running on port 3000<br>> Outline gateway-serviceproduct-service Product service running on port 3001Gateway service running on port 3003<br>> Timeline<br>②0△0 Ln 34, Col 1 Spaces: 2 U-T-8CRLF {} Compose 8 (-) Go Live<br>Sunny29.C 田 QSearch ENGIN 06/12/202616:53<br><!-- End of picture text -->

## **7. Testing Services Using CURL** 

I used the following commands to check whether each service was responding correctly:  curl.exe http://localhost:3000/health curl.exe http://localhost:3001/health curl.exe http://localhost:3003/health 

 **Result:** All three services responded successfully, confirming that their health endpoints were working. 



<!-- Start of picture text -->
FileEdit Selection View Go Run Micro-services-task   edn 口<br>Explorer Dockerfile..)gatewaey-service Dockerfile .../product-service Docker-compose.yaml × Dockerfile ..\user-service {) package,json ①<br> Open Editors Microservices >Docker-compose.yaml<br>Dockerfile Microservices\product-serviceDockerfile Microservices\gateway-service 302 services:networks:<br>Docker-compose.yaml Microservices microservices-network:<br>Dockerfile Microservices\user-service EE ZETE driver: bridge<br>{} package,json Microservices\user-service<br> Micro-services-task<br>田<br> Microservices<br> gateway-service<br>Js app.js<br>Dockerfile ProblemsOutput Debug Console Terminal Ports powershell- Microservices+… |×<br>{} packagejson PS D:Micro-services-task> cd Microservices/<br> product-service PS D:Wicro-services-taskWicroservices> curl.exe http://localhost:300e/health<br>Js app.js {"status":"User Service is healthy"}<br>Dockerfile PS D:Wicro-services-taskWicroservices> curl.exe http://localhost:3800/users<br>[{"id":1,"name":"John Doe"},{"id":2,"name":"Jane Smith"}]<br>{} packagejson PS D:Wicro-services-taskWicroservices> curl.exe http://localhost:3001/health<br> user-service {"status":"Product Service is healthy"}<br>Js app.js PS D:Micro-services-taskMicroservices> curl.exe http://localhost:3001/products<br>Dockerfile<br>PS D:Wicro-services-taskMicroservices> curl.exe http://localhost:3003/health<br>{} packagejson {"status":"Gateway Service is healthy"}<br>Docker-compose.yaml PS D:Wicro-services-task\icroservices> curl.exe http://localhost:3003/api/users<br>[{ (::P}{_ ::}]<br>PS D:Wicro-services-taskMicroservices> curl.exe http://localhost:3003/api/products<br>[{"id":1,"name":"Laptop","price":999},{"id":2,"name":"Phone","price":699}]<br>PS D: Wicro-services-taskWicroservices><br>> Outline<br>Timeine<br>②0Δ0 Ln 34, Col 1 Spaces: 2 UTF-8 CRLF { } Compose8 -) Go Live<br>292 bSearch ENG 物 06/12/202616:56<br><!-- End of picture text -->

