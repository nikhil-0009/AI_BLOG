
# Stage 1: Build the React application with alpine node js linux image
FROM node:20-alpine AS build

# Set working directory
WORKDIR /app

# Copy dependency files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy application source code
COPY . .

# Build the production application
RUN npm run build


# Stage 2: Serve fresh start for the  application using Nginx
FROM nginx:alpine

# Copy production build from Stage 1
COPY --from=build /app/dist /usr/share/nginx/html

COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose Nginx port
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
