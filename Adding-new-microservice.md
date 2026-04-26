## 🛠️ 5. How to Add a New Microservice

**Step 1: Generate the NestJS App**
Open your terminal in the root folder of the project and run (example):
`npx @nestjs/cli new catalog-service --package-manager npm`

**Step 2: Add the Dockerfile**
Create a `Dockerfile` inside your new `catalog-service/` folder. You can copy the one from `upload-service`, but make sure to remove the FFmpeg line if this service doesn't process video!
```dockerfile
FROM node:20-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "run", "start:dev"]

**Step 3: Update docker-compose.yml**
(example)

catalog-service:
    container_name: nest-catalog-service
    build:
      context: ./catalog-service
      dockerfile: Dockerfile
    ports:
      - "3002:3000" # Unique port!
    volumes:
      - ./catalog-service:/usr/src/app
      - /usr/src/app/node_modules
    environment:
      - NODE_ENV=development