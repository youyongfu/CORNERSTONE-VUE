FROM node:20-alpine as builder
WORKDIR /app
# 复制所有依赖描述文件
COPY package*.json ./
# 使用 npm ci 严格按照 lock 文件安装
RUN npm ci --registry=https://registry.npmmirror.com
COPY package.json ./
COPY package-lock.json ./
RUN npm run build

# 第二阶段保持不变
FROM nginx:stable-alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]