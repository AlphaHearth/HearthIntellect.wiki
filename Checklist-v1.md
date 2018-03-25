# HearthIntellect v1 开发进程

数据准备：
- [ ] 在 [HearthstoneJSON.com](https://hearthstonejson.com/) 上下载卡牌数据 JSON 文件
- [ ] 编写爬虫程序，从 [Hearthhead.com](http://www.hearthhead.com/) 上获取卡牌图片

Frontend Container：
- [ ] 在 [HearthIntellect-Pages](https://github.com/AlphaHearth/HearthIntellect-Pages) 项目中实现前端页面
- [ ] 使用 [Nginx 镜像](https://hub.docker.com/_/nginx/)编写 Dockerfile，确认能够返回前端页面并将查询请求转发至 Server Container（需要编写 Nginx 配置文件）
- [ ] 接入 [Docker Hub](https://hub.docker.com/)，实现镜像自动构建

Server Container：
- [ ] 在 [HearthIntellect](https://github.com/AlphaHearth/HearthIntellect) 项目中实现 Server
- [ ] 使用 [NodeJS 镜像](https://hub.docker.com/_/node/) 编写 Dockerfile
- [ ] 接入 [Docker Hub](https://hub.docker.com/)，实现镜像自动构建

部署：
- [ ] 编写 `docker-compose.yaml`，以使用 [Docker Compose](https://docs.docker.com/compose/) 启动系统的三个服务
- [ ] 使用 [`mongoimport`](https://docs.mongodb.com/manual/reference/program/mongoimport) 将先前下载的卡牌数据导入到 MongoDB 中
- [ ] 在阿里云中设置域名 DNS 规则，正式上线
