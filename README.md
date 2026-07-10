# dockerized_js
A simple Dockerized Node.js application that demonstrates how to containerize and run a JavaScript program using Docker. This project includes a basic Node.js script and a Dockerfile for building and running the application.


# Dockerized JavaScript App

This project demonstrates how to run a simple Node.js application inside a Docker container.

## Project Structure

```text
dockerized_js/
├── Dockerfile
├── app.js
└── README.md
```

## Dockerfile

```dockerfile
FROM node:20

WORKDIR /app

COPY . .

CMD ["node", "app.js"]
```

## app.js

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

## Build the Docker Image

```bash
docker build -t dockerized_js .
```

## Run the Container

```bash
docker run --rm dockerized_js
```

## Output

```text
1
2
3
4
5
```

## Technologies Used

- Docker
- Node.js 20
- JavaScript

## Author

**Fahim Abdullah Al**
