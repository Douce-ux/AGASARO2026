
# Use Node.js 22 slim image
FROM node:22-slim

# Set working directory
WORKDIR /app

# Copy dependency files
COPY package*.json ./

# Install exact dependencies
RUN npm ci --omit=dev

# Copy application files
COPY . .

# Expose application port
EXPOSE 3000

# Start BMI Calculator
CMD ["node", "server.js"]

