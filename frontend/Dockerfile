ARG NGINX_VERSION=1.27-alpine

# estágio de build
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
ARG REACT_APP_BACKEND_URL
ENV REACT_APP_BACKEND_URL=$REACT_APP_BACKEND_URL
RUN npm run build

# estágio final
FROM nginx:${NGINX_VERSION}
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
