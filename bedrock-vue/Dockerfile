FROM node:20-alpine as builder
WORKDIR /app

# 复制完整的 lock 文件（必须存在）
COPY package*.json ./
# 如果有 npm-shrinkwrap.json 也一起复制
COPY package-lock.json ./

# 使用 npm ci 代替 install
RUN npm ci --registry=https://registry.npmmirror.com

COPY . .
RUN npm run build