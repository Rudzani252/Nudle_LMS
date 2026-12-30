FROM node:22-alpine AS build 

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


#serve using nginx

FROM nginx:alpine

# Remove default Nginx configuration
RUN rm /etc/nginx/conf.d/default.conf

# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf


# Copy production build
COPY --from=build /app/dist /usr/share/nginx/html

# Expose web server port
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]