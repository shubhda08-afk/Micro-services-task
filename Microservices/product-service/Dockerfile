
# Use Node.js base image
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy package.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application code
COPY . .

# Expose Product Service port
EXPOSE 3001

# Start the application
CMD ["node", "app.js"]
