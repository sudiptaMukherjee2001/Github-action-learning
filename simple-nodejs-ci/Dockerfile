FROM ubuntu:24.04

WORKDIR /app

COPY package.json package-lock.json ./

RUN apt-get update && apt-get install -y nodejs npm

RUN npm install

COPY . .

CMD ["node", "index.js"]
