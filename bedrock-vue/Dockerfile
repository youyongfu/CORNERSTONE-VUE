FROM node:20-alpine as builder
WORKDIR /app

# 复制依赖清单（需要 package-lock.json）
COPY package*.json package-lock.json ./

# 严格按 lock 文件安装，不会改变版本
RUN npm ci --registry=https://registry.npmmirror.com

COPY . .
RUN npm run build

FROM nginx:stable-alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]