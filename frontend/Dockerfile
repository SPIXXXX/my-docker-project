FROM node:20

WORKDIR /app

# Copy package.json first for caching
COPY package*.json ./
RUN npm install

# Copy Angular source
COPY . .

# Expose Angular default port
EXPOSE 4200

# Run Angular dev server accessible outside container
CMD ["npm", "run", "start", "--", "--host", "0.0.0.0", "--poll=2000"]
