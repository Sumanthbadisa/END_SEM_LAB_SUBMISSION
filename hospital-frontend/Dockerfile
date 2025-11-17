# ---------- Build stage ----------
FROM node:18-alpine AS build-stage
WORKDIR /app

# install deps
COPY package*.json ./
RUN npm ci

# copy source & build
COPY . .
RUN npm run build

# ---------- Production stage (nginx) ----------
FROM nginx:stable-alpine AS production-stage
# Remove default nginx static files
RUN rm -rf /usr/share/nginx/html/*

# Copy built static files from build-stage
COPY --from=build-stage /app/dist /usr/share/nginx/html

# Optional: copy custom nginx config (uncomment if you add nginx.conf)
# COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
