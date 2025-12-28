# Base image
FROM node:18-alpine

WORKDIR /app

# Install dependencies
COPY package.json package-lock.json* ./
RUN npm install

# Copy source
COPY . .

# Build not needed for dev, but good practice
# RUN npm run build

EXPOSE 3000

CMD ["npm", "run", "dev"]
