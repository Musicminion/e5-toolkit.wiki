### 体验E5 next全新界面

> 由于安全原因，不提供任何形式的试用/演示站点，如果您也在部署，请不要将网站暴露在公共网络上。

E5 Next经过我投入大量的时间（指花了一天）重构前端代码，使用了最新的Ant Design作为设计语言，E5 Next的前端界面如下，欢迎体验。具体特点包括：
- 神里绫华主题和配色的界面
- 移动端的支持!
- 更加友好的用户输入提示
- 用户客户端ID和租户目录的UUID校验
- 清晰的路由和功能的简化
- 敏感信息的加密处理(隐藏密钥等所有敏感信息)


![image](https://github.com/Musicminion/e5-toolkit/assets/84625273/2038dcb8-f907-4178-9a4b-09fa0dd4f4ce)

要体验最新版，只需要进行下面的操作：
```bash
cd ~/e5-toolkit
vim docker-compose.yml
# 然后修改为如下图所示，替换latest为next
```

<img width="343" alt="f16ca3799be140c6eb5f637193eb18c4" src="https://github.com/Musicminion/e5-toolkit/assets/84625273/c58996b8-f1c7-47d2-8e62-8ebf1f76c253">

然后，执行下面的语句：
```bash
sudo docker-compose down  # 停止原来的服务
sudo docker-compose pull  # 拉取镜像
sudo docker-compose up -d # 启动服务
```

