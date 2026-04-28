# 阶段一：构建阶段
# 使用 Node.js 官方镜像进行编译
FROM node:18-alpine as build-stage
WORKDIR /app
# 复制 package 文件并安装依赖
COPY package*.json ./
RUN npm install
# 复制所有源代码并构建项目
COPY . .
RUN npm run build

# 阶段二：生产阶段
# 使用更轻量的 Nginx 镜像提供 Web 服务
FROM nginx:stable-alpine as production-stage
# 将构建阶段的产物复制到 Nginx 的静态文件目录
COPY --from=build-stage /app/dist /usr/share/nginx/html
# 复制自定义 Nginx 配置文件 (可选)
COPY nginx.conf /etc/nginx/conf.d/default.conf

# 暴露 80 端口
EXPOSE 80
# 启动 Nginx
CMD ["nginx", "-g", "daemon off;"]