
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

# Expose User Service port
EXPOSE 3000

# Start the application
CMD ["node", "app.js"]
