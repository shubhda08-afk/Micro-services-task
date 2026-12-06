# Steps to Containerize Microservices

## 1. Building the Gateway Service Docker Image

After creating the Dockerfile inside the `gateway-service` folder, I ran:

```bash
docker build -t gateway-service ./gateway-service
```

- `docker build`: Builds a Docker image.
- `-t gateway-service`: Gives the image its name.
- `./gateway-service`: Specifies the folder containing the Dockerfile and application files.

To verify the image:

```bash
docker images
```

The `gateway-service:latest` image was successfully created.

## 2. Building the User Service Docker Image

I used the following command to build the User Service image:

```bash
docker build -t user-service ./user-service
```

- `docker build`: Builds a Docker image.
- `-t user-service`: Gives the image its name.
- `./user-service`: Specifies the service folder.

I used `docker images` to verify that the `user-service:latest` image was created successfully.

## 3. Building the Product Service Docker Image

I used the following command to build the Product Service image:

```bash
docker build -t product-service ./product-service
```

- `docker build`: Builds a Docker image.
- `-t product-service`: Gives the image its name.
- `./product-service`: Specifies the service folder.

I used `docker images` to verify that the `product-service:latest` image was created successfully.

## 4. Creating Docker Compose Configuration

After building all three images, I created a `docker-compose.yml` file to configure the services, ports and network.

I used the following command to create and start all three containers in the background:

```bash
docker compose up -d
```

## 5. Checking Container Status

To check whether all three containers were running, I used:

```bash
docker ps
```

All three containers (User, Product and Gateway Service) were successfully created and started in the background.

## 6. Checking Service Logs

I used the following command to view the logs of all three services in real time:

```bash
docker compose logs -f
```

This helped me monitor the services and check for any errors while they were running.

## 7. Testing Services Using CURL

I used the following commands to check whether all three services were responding correctly:

```bash
curl.exe http://localhost:3000/health
curl.exe http://localhost:3001/health
curl.exe http://localhost:3003/health
```

**Result:** All three services responded successfully, confirming that their health endpoints were working.
1. gateway-service image created: <img width="1365" height="852" alt="Verfied running containers" src="https://github.com/user-attachments/assets/7025b902-20b8-4260-950e-e02c880fb2fd" />
2. user-service image created: <img width="1363" height="760" alt="Verfied Container logs" src="https://github.com/user-attachments/assets/fe4bdf3b-9c41-4d97-845a-7806e1a22cde" />
3. product service image created: <img width="1359" height="715" alt="user-service image created" src="https://github.com/user-attachments/assets/8fe9efa2-c3b3-4a4e-9e00-558a7357396f" />
4. Through yaml, container created and running the background: <img width="1363" height="758" alt="Through yaml, container created and running the background" src="https://github.com/user-attachments/assets/5ca9a1f8-2882-4e0c-82b4-943648955453" />
5. Verified Running containers: <img width="1353" height="757" alt="Testing and Validation of status" src="https://github.com/user-attachments/assets/4646d62b-9244-449a-9437-11a87af802c1" />
6. Verfied Container logs for real-time status: <img width="1352" height="757" alt="Product service image created" src="https://github.com/user-attachments/assets/eda2e05a-5dba-4701-8ba1-505237a030fb" />
7. Testing and Validation of status: <img width="1357" height="766" alt="Gateway-service image created" src="https://github.com/user-attachments/assets/40687160-37d2-438e-adc7-7c6c392a74a0" />
