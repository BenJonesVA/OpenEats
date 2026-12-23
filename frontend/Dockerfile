# --- Stage 1: build the static SvelteKit output ---
# The output is static, so build it on the native platform even for arm64 images.
FROM --platform=$BUILDPLATFORM node:20-alpine AS build

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# --- Stage 2: serve the static build with Nginx ---
FROM nginx:alpine

COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
