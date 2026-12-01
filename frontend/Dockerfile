FROM nginx:alpine

# Upgrade Alpine packages to patched versions
RUN apk upgrade --no-cache

COPY index.html /usr/share/nginx/html/index.html
COPY script.js /usr/share/nginx/html/script.js
COPY style.css /usr/share/nginx/html/style.css
COPY nginx.conf /etc/nginx/conf.d/default.conf