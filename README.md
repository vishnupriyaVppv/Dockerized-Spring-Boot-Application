# Dockerized Spring Boot REST API

## Project Description
This project demonstrates how to build a REST API using Spring Boot and containerize it using Docker.  
The application exposes a simple API endpoint and runs inside a Docker container.

## Technologies Used
- Java
- Spring Boot
- Maven
- Docker
- Linux

## Project Structure
demo/
 ├── src/
 ├── Dockerfile
 ├── pom.xml
 └── README.md

## Build the Application

Run Maven build:

mvn clean package

This creates:

target/demo-0.0.1-SNAPSHOT.jar

## Build Docker Image

docker build -t springboot-demo .

## Run Docker Container

docker run -d -p 8080:8080 springboot-demo

## Test API

Open browser:

http://localhost:8080/hello

or use curl:

curl http://localhost:8080/hello

## Expected Output

Hello from Spring Boot REST API!

## Author
Vishnu Priya
