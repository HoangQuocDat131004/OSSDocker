# Sử dụng Node.js bản 20 (Bản ổn định)
FROM node:20-alpine

# Thiết lập thư mục làm việc
WORKDIR /app

# Mở cổng 5173 (Cổng mặc định của Vite React)
EXPOSE 5173

# Lệnh mặc định để giữ container chạy (sẽ bị ghi đè bởi docker-compose)
CMD ["npm", "run", "dev", "--", "--host"]