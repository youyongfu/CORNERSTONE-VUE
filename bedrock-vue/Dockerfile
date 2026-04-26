# 第一阶段：构建阶段，使用 Node.js 镜像来编译项目
FROM node:20-alpine as builder
WORKDIR /app

# 复制 package 文件并安装依赖（利用 Docker 缓存层）
COPY package*.json ./
RUN npm config set registry https://registry.npmmirror.com && npm install

# 复制所有源码并构建项目
COPY . .
RUN npm run build

# 第二阶段：运行阶段，使用轻量级的 Nginx 镜像
FROM nginx:stable-alpine
# 从上一阶段复制构建好的静态文件到 Nginx 的目录
COPY --from=builder /app/dist /usr/share/nginx/html
# 复制自定义的 Nginx 配置文件
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]