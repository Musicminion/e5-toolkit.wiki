> 为了让调用的API更加多元化，我添加了调用读取Onedrive文件的API，读取过程中，只会读取文件的元信息，比如文件名称、文件大小、文件链接，不会保存也不会转发文件。您可以手动选择是否打开

**先确保你用来调用API的账号可以登录office365里面的Onedrive**！有些用户可能担心隐私问题，会单独新开一个组织账号，来专门进行调用，这样的用户，请先去分配许可证！

首先修改项目配置文件(如果是老版本的，需要手动加上这句话到配置文件[config.env](https://github.com/Musicminion/e5-toolkit/blob/main/config.env)中)：
```
OUTLOOK_PLUGINAPICALL=false
```
修改为：
```
OUTLOOK_PLUGINAPICALL=true
```

同时去Azure面板，授权File.Read相关的权限(All最好也加上)：
<img width="852" alt="截屏2023-09-11 13 12 03" src="https://github.com/Musicminion/e5-toolkit/assets/84625273/a20b5e0f-c409-4f12-981f-ad578e68cffd">

最后，重启项目
```
cd ~/e5-toolkit
sudo docker-compose down # stop all docker containers
sudo docker-compose pull # repull all images
sudo docker-compose up -d # start all service about e5
```
