⚠️⚠️⚠️警告！该文档已过时。请勿按照本文档搭建节点。

# Jouleverse见证节点配置指南

作者：Jacky.L

## **1、准备机器&系统&网络**

● 1.1、准备好机器，可以是云服务器（阿里云/腾讯云/青云），也可以是本地的笔记本/电脑（本地节点供开发测试之用，不能参与core的贡献空投奖励）

  ○ 参考机器配置（最低配置）：CPU2核、内存4GB、磁盘40GB

  ○ eg.  [阿里云ECS机器申请链接](https://www.aliyun.com/daily-act/ecs/activity_selection?userCode=wdv6iv8o) 

● 1.2、准备好系统 

  ○ 系统建议：Ubuntu 22.04 64位

  ○ 也可以是其它系统，但需要自己保证能顺利安装下面步骤2中的Docker环境

● 1.3、网络端口

  ○ 确保30311和8501两个端口是正常的（本机防火墙、路由规则）

  ○ eg. 以阿里云为例，只需要在ECS绑定的安全分组中配置如下规则

![图片](https://user-images.githubusercontent.com/86768179/228611150-9588e540-f542-4b16-b220-fbc310f245d4.png)

## **2、安装依赖 Docker**

● 此处以Ubuntu系统举例，可以直接按下面的命令来安装，也可以参考Docker官方文档：https://docs.docker.com/engine/install/ubuntu/

● docker 版本建议 >= 20.10.21

```
> sudo apt-get update
> sudo apt-get install -y\
    ca-certificates \
    curl \
    gnupg \
    lsb-release
> sudo mkdir -p /etc/apt/keyrings
> curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
> echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
> sudo apt-get update
> sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
-- 最后这一步命令只是用来验证docker可以正常工作，可以不跑
> sudo docker run hello-world
```
![图片](https://user-images.githubusercontent.com/86768179/228623734-f79b96e4-b72a-4e69-b029-a9c68ed6a662.png)

## **3、运行Jouleverse见证节点**

* 3个命令即可运行出一个见证节点
```
-- 3.1、初始化挂载目录 （本地新建data目录可以自己定制，但在后面run镜像时需要将data挂载上)
> sudo mkdir -p /data/yuanma/mainnet/log
-- 3.2、拉取Jouleverse镜像
> sudo docker pull registry.cn-qingdao.aliyuncs.com/yuanma_chain/yuanma_chain_ubt:1.3
-- 3.3、运行Jouleverse见证节点
> sudo docker run --name yuanma_chain_ubt -v /data:/data -p 8000:8000 -p 30311:30311/tcp -p 30311:30311/udp -p 8501:8501 -itd registry.cn-qingdao.aliyuncs.com/yuanma_chain/yuanma_chain_ubt:1.3 /bin/bash -c "/yuanma_chain/bin/ini_yuanma_chain.sh"
```

* 查看运行状态

```
-- 查看镜像运行状态
> docker ps
-- 查看见证节点运行状态（日志）
> head /data/yuanma/mainnet/log/workerr.log
> tail -n100 -f /data/yuanma/mainnet/log/workerr.log
-- 尝试进入容器查看运行情况
> docker exec -it yuanma_chain_ubt /bin/bash
-- 查看镜像内supervisor管理的进程状态
> supervisorctl status all
-- 镜像内打开geth命令终端，并输出查看其它见证节点peers的命令
> /yuanma_chain/bin/geth attach /data/yuanma/mainnet/geth.ipc
> admin.peers 

```

* 查看运行中的镜像
![图片](https://user-images.githubusercontent.com/86768179/228627014-59361b01-2306-48ac-ad10-6a41529f7439.png)

* 查看节点运行日志
![图片](https://user-images.githubusercontent.com/86768179/228627153-7691bbac-08a0-4ac5-8e44-2f8ece0e2da8.png)

![图片](https://user-images.githubusercontent.com/86768179/228627201-4dc27330-39f8-4cd1-a971-4933c51419e5.png)

* 容器内查看见证节点发现列表
![图片](https://user-images.githubusercontent.com/86768179/228627355-bf5a4c1f-9041-4232-b125-50df287929a3.png)

* 查看镜像内supervisor管理的进程状态

![图片](https://user-images.githubusercontent.com/86768179/228627431-e8c8ae8b-1e4d-49cc-ba79-658d7d5549c6.png)




