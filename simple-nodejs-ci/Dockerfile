FROM ubuntu:24.04

WORKDIR /app

COPY simple-nodejs-ci/package.json simple-nodejs-ci/package-lock.json ./

RUN apt-get update && apt-get install -y nodejs npm

RUN npm install

COPY simple-nodejs-ci/. .

CMD ["node", "index.js"]
