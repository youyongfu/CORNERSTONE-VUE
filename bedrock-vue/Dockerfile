FROM node:20-alpine as builder
WORKDIR /app

# 复制依赖清单（通配符，防止 lock 文件缺失导致失败）
COPY package*.json ./

# 使用 npm install 代替 npm ci（依然会使用现有的 lock 文件，若没有则会生成）
RUN npm install --registry=https://registry.npmmirror.com

COPY . .
RUN npm run build

FROM nginx:stable-alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]