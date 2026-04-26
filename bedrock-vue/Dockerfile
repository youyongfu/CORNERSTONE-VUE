FROM node:20-alpine as builder
WORKDIR /app

# 第一步：先复制所有依赖清单文件（包括 lock 文件）
COPY package.json package-lock.json ./

# 第二步：再用 npm ci 精确安装依赖
RUN npm ci --registry=https://registry.npmmirror.com

# 第三步：复制源码并构建
COPY package*.json ./
RUN npm run build

# 第二阶段：Nginx 运行
FROM nginx:stable-alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]