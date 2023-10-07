# Jouleverse Mainnet 节点搭建指南

版本：
* 1.2 evan.j 2023.10.7 use rc 20231007
* 1.1 evan.j 2023.10.4 fix ports
* 1.0 evan.j 2023.9.29

## PoWh激励标准

主网记账节点或见证节点要求独立主机、独立IP运行，每节点每月计5h算力。

## 简明步骤

1. 准备keystore账户，用户签名出块
2. 准备独立云主机、独立IP，最低配置（2核4G内存40G硬盘），Ubuntu 20.04 Linux带docker，防火墙打开30311/tcp和30311/udp （见证节点请再打开8501/tcp）【注意与testnet端口号皆有不同】
3. 下载节点软件包 jouleverse-node-20231007.tar.gz ，并启动节点
4. 在节点群里通知其他节点投票，批准自己节点入网
5. 入网后，填写主网节点信息采集表

其中，keystore准备和云主机准备参考测试网节点搭建指南，不再赘述。不要混用测试网的keystore。主网记账节点云主机请确保至少1年或以上有效期，以持续稳定运行。

## 准备工作

登陆云主机控制台，从github repo下载rc 20231007版本的软件包：
```
wget https://github.com/Jouleverse/jouleverse-node/archive/refs/tags/jouleverse-node-20231007.tar.gz
```

检查shasum： ``` shasum jouleverse-node-20231007.tar.gz ``` 
结果应该是 
```
999a287eacc7a05d308007a63dc6a1dd707cf217  jouleverse-node-20231007.tar.gz
```
这证明软件包未损坏或被篡改。

解压缩：```tar xvfz jouleverse-node-20231007.tar.gz```

解压缩出来的目录名称需要改一下：```mv jouleverse-node-jouleverse-node-20231007 jouleverse-node-20231007```

拉docker镜像（如果拉过就不需要了）：```sudo docker pull ubuntu:20.04```

## 初始化数据目录

创建目录（若创建过就不需要了）：```mkdir ~/data```

初始化mainnet数据目录：```sudo docker run -v ~/jouleverse-node-20231007:/j -v ~/data:/data -it ubuntu:20.04 /j/geth init --datadir /data/mainnet /j/genesis-mainnet.json```

---
如果要启动记账节点，则还需要创建mainnet.keystore和password-mainnet.txt两个文件：（见证节点不需要）

把主网签块账户keystore内容贴到主机上 ~/data/mainnet.keystore ，并创建密码文件 ~/data/password-mainnet.txt 。粘贴和创建方法参考测试网节点搭建指南。创建好之后用```cat ~/data/mainnet.keystore``` 和 ```cat ~/data/password-mainnet.txt```检查一下内容正确无误。

把keystore文件拷贝到正确位置：```sudo cp ~/data/mainnet.keystore ~/data/mainnet/keystore/```

## 选项一：启动见证节点

一条命令删除所有stopped容器（当遇到提示容器已存在错误时可随时执行）：```sudo docker container prune```

启动见证节点（前台方式，按Ctrl+C键中止运行）：
```
sudo docker run -v ~/jouleverse-node-20231007:/j -v ~/data:/data --name "jouleverse-mainnet" -p 30311:30311/tcp -p 30311:30311/udp -p 8501:8501 -it ubuntu:20.04 /j/geth --config /j/node-mainnet-witness.toml --snapshot=false --ignore-legacy-receipts
```

观察节点运行日志，应该能够找到其他节点并开始同步区块链，出现类似这样的日志：
```
INFO [09-28|12:52:39.426] Imported new chain segment               blocks=2048 txs=2 mgas=0.042 elapsed=3.446s      mgasps=0.012 number=37943 hash=a43ebf..37a8c0 age=11mo3w42m dirty=2.69KiB
INFO [09-28|12:52:43.182] Imported new chain segment               blocks=2048 txs=13 mgas=0.273 elapsed=3.732s      mgasps=0.073 number=39991 hash=110c48..f0999f age=11mo2w6d  dirty=2.69KiB
INFO [09-28|12:52:46.944] Imported new chain segment               blocks=2048 txs=3  mgas=0.063 elapsed=3.747s      mgasps=0.017 number=42039 hash=1a0a88..98d165 age=11mo2w6d  dirty=2.69KiB
INFO [09-28|12:52:50.256] Imported new chain segment               blocks=2048 txs=1  mgas=0.021 elapsed=3.291s      mgasps=0.006 number=44087 hash=3ed781..448020 age=11mo2w5d  dirty=2.69KiB
```

按下 Ctrl+C 中止节点运行，重新以下述命令后台运行节点（关闭远程终端后会持续运行）：
```
sudo docker run -v ~/jouleverse-node-20231007:/j -v ~/data:/data --name "jouleverse-mainnet" -p 30311:30311/tcp -p 30311:30311/udp -p 8501:8501 -d ubuntu:20.04 /j/geth --config /j/node-mainnet-witness.toml --snapshot=false --ignore-legacy-receipts
```

确认节点成功运行：```sudo docker ps```

检查后台运行节点的日志（需要时使用）：```sudo docker logs -n 100 -f jouleverse-mainnet```

进入后台运行节点的控制台（需要时使用）：```sudo docker exec -it jouleverse-mainnet /j/geth attach /data/mainnet/geth.ipc```

## 选项二：启动记账节点

一条命令删除所有stopped容器（如果提示容器已存在错误的话）：```sudo docker container prune```

启动记账节点（前台方式，按Ctrl+C键中止运行）：
```
sudo docker run -v ~/jouleverse-node-20231007:/j -v ~/data:/data --name "jouleverse-mainnet" -p 30311:30311/tcp -p 30311:30311/udp -it ubuntu:20.04 /j/geth --config /j/node-mainnet-miner.toml --snapshot=false --ignore-legacy-receipts --unlock '0xddbe0d8374c6180e1a62249ad5caa7e4b64c0f4c' --password /data/password-mainnet.txt --mine
```
注：请将 0xddbe0d8374c6180e1a62249ad5caa7e4b64c0f4c 替换为你自己的mainnet.keystore主网签块账户地址。

观察节点运行日志，应该能够找到其他节点并开始同步区块链（日志同上），同时，还应该能看到尝试出块和“未授权的签块者”错误信息，类似：
```
WARN [09-28|12:52:18.033] Block sealing failed                     err="unauthorized signer"
```

按下 Ctrl+C 中止节点运行，删除容器（命令见上方），重新以下述命令后台运行节点（关闭远程终端后会持续运行）：
```
sudo docker run -v ~/jouleverse-node-20231007:/j -v ~/data:/data --name "jouleverse-mainnet" -p 30311:30311/tcp -p 30311:30311/udp -d ubuntu:20.04 /j/geth --config /j/node-mainnet-miner.toml --snapshot=false --ignore-legacy-receipts --unlock '0xddbe0d8374c6180e1a62249ad5caa7e4b64c0f4c' --password /data/password-mainnet.txt --mine
```
注：请将 0xddbe0d8374c6180e1a62249ad5caa7e4b64c0f4c 替换为你自己的mainnet.keystore主网签块账户地址。

确认节点成功运行：```sudo docker ps```

检查后台运行节点的日志（需要时使用）：```sudo docker logs -n 100 -f jouleverse-mainnet```

进入后台运行节点的控制台（需要时使用）：```sudo docker exec -it jouleverse-mainnet /j/geth attach /data/mainnet/geth.ipc```

## clique投票方法

与测试网相同。不再赘述。

## 主网节点登记表

https://docs.qq.com/form/page/DTEp2cEdsa0lTelB0

## 记账节点入网和退网流程【必读】

入网：

启动节点，完整同步区块链 -> 登记节点信息 -> 请其他节点投票批准自己节点出块 -> 检查是否已经正常出块

退网：

请其他节点投票移除自己的节点 -> 检查出块情况，确认自己节点已不在网络中 -> 关闭节点

