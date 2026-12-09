
# 1. Select Node.js base image
#Downloads the Node.js 20 Alpine base image if it's not already available.
#Alpine is a lightweight Linux distribution.
#Gives our container a Node.js runtime.


FROM node:20-alpine

# 2. creates and sets /app as  working directory inside container

WORKDIR /app

# 3. Copy package.json and package-lock.json files into /app directory in container

COPY package*.json ./

# 4. Install production dependencies only, omitting dev dependencies to reduce image size and improve security. 

RUN npm ci --omit=dev

# 5. Copy  the remaining application source code to /app directory in container. This includes all files and directories in the current context (the directory containing the Dockerfile) except those specified in .dockerignore.

COPY . .

# 6. Set environment to production to optimize performance and disable development features in Node.js applications.

ENV NODE_ENV=production

# 7. Document application port
EXPOSE 3000

# 8. Start backend server using npm start command. This command runs the start script defined in package.json, which typically starts the Node.js application.

CMD ["npm", "start"]
