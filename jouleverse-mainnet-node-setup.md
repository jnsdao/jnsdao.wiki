注意：本教程最新版本已迁移至Jouleverse/jouleverse-node wiki，请移步查看：https://github.com/Jouleverse/jouleverse-node/wiki

# Jouleverse Mainnet 节点搭建指南

版本：
* 1.4 evan.j: 2024.1.3 节点包改用最新的rc 20240103; 登记表增加转入质押WJ的交易hash; 修改入网、退网流程
* 1.3 evan.j: 2023.10.24 简化节点运行步骤；添加备份nodekey的方法
* 1.2 evan.j 2023.10.7 use rc 20231007
* 1.1 evan.j 2023.10.4 fix ports
* 1.0 evan.j 2023.9.29

## PoWh激励标准

主网记账节点或见证节点要求独立主机、独立IP运行，每节点每月计5h算力。

## 简明步骤

1. 准备keystore账户，用户签名出块
2. 准备独立云主机、独立IP，最低配置（2核4G内存40G硬盘），Ubuntu 20.04 Linux带docker，防火墙打开30311/tcp和30311/udp （见证节点请再打开8501/tcp）【注意与testnet端口号皆有不同】
3. 下载节点软件包 jouleverse-node-20240103.tar.gz ，并启动节点
4. 在节点群里通知其他节点投票，批准自己节点入网
5. 入网后，填写主网节点信息采集表

其中，keystore准备和云主机准备参考测试网节点搭建指南，不再赘述。不要混用测试网的keystore。主网记账节点云主机请确保至少1年或以上有效期，以持续稳定运行。

## 准备工作

登陆云主机控制台，从github repo下载rc 20240103版本的软件包：
```
wget https://github.com/Jouleverse/jouleverse-node/archive/refs/tags/jouleverse-node-20240103.tar.gz
```

检查shasum： ``` shasum jouleverse-node-20240103.tar.gz ``` 
结果应该是 
```
e416391a4eff48fb11c64373ad1c2c60b06a8051  jouleverse-node-20240103.tar.gz
```
这证明软件包未损坏或被篡改。

解压缩：```tar xvfz jouleverse-node-20240103.tar.gz```

解压缩出来的目录名称需要改一下：```mv jouleverse-node-jouleverse-node-20240103 jouleverse-node-20240103```

拉docker镜像（如果拉过就不需要了）：```sudo docker pull ubuntu:20.04```

## 初始化数据目录

如果是第一次运行节点：

> 创建目录（若创建过就不需要了）：```mkdir ~/data```

> 初始化mainnet数据目录：```sudo docker run -v ~/jouleverse-node-20240103:/j -v ~/data:/data -it ubuntu:20.04 /j/geth init --datadir /data/mainnet /j/genesis-mainnet.json```

如果是重做节点数据，重新运行节点，但是希望保持节点id和enode不变（方法关键在于备份nodekey）：

> 备份nodekey：```sudo cp ~/data/mainnet/geth/nodekey ~/data/nodekey```

> 查看一下备份的nodekey：```sudo cat ~/data/nodekey && echo``` 内容应该是一个十六进制字符串（没有开头的0x）

> 删除节点数据：```sudo mv ~/data/mainnet ~/data/mainnet.old```

> 重新初始化mainnet数据目录：命令同上

> 把刚刚备份的nodekey文件拷贝到新的mainnet目录里：```sudo cp ~/data/nodekey ~/data/mainnet/geth/nodekey```

---
如果要启动记账节点，则还需要创建mainnet.keystore和password-mainnet.txt两个文件：（见证节点不需要）

把主网签块账户keystore内容贴到主机上 ~/data/mainnet.keystore ，并创建密码文件 ~/data/password-mainnet.txt 。粘贴和创建方法参考测试网节点搭建指南。创建好之后用```cat ~/data/mainnet.keystore``` 和 ```cat ~/data/password-mainnet.txt```检查一下内容正确无误。

把keystore文件拷贝到正确位置：```sudo cp ~/data/mainnet.keystore ~/data/mainnet/keystore/```

## 选项一：启动见证节点

一条命令清除所有已停止的容器（当遇到提示容器已存在错误时可随时执行）：```sudo docker container prune```

启动见证节点。执行下述命令，后台运行节点（关闭远程终端后会持续运行）：
``` sudo docker run -v ~/jouleverse-node-20240103:/j -v ~/data:/data --name "jouleverse-mainnet" -p 30311:30311/tcp -p 30311:30311/udp -p 8501:8501 -d ubuntu:20.04 /j/geth --config /j/node-mainnet-witness.toml --snapshot=false --ignore-legacy-receipts ```

确认节点成功运行：```sudo docker ps```

检查后台运行节点的日志：```sudo docker logs -n 100 -f jouleverse-mainnet```

观察节点运行日志，应该能够找到其他节点并开始同步区块链，出现类似这样的日志：
```
INFO [09-28|12:52:39.426] Imported new chain segment               blocks=2048 txs=2 mgas=0.042 elapsed=3.446s      mgasps=0.012 number=37943 hash=a43ebf..37a8c0 age=11mo3w42m dirty=2.69KiB
INFO [09-28|12:52:43.182] Imported new chain segment               blocks=2048 txs=13 mgas=0.273 elapsed=3.732s      mgasps=0.073 number=39991 hash=110c48..f0999f age=11mo2w6d  dirty=2.69KiB
INFO [09-28|12:52:46.944] Imported new chain segment               blocks=2048 txs=3  mgas=0.063 elapsed=3.747s      mgasps=0.017 number=42039 hash=1a0a88..98d165 age=11mo2w6d  dirty=2.69KiB
INFO [09-28|12:52:50.256] Imported new chain segment               blocks=2048 txs=1  mgas=0.021 elapsed=3.291s      mgasps=0.006 number=44087 hash=3ed781..448020 age=11mo2w5d  dirty=2.69KiB
```

日志不断产生，持续同步区块，则说明节点正常运行了！（随时按 Ctrl + C 退出查看日志 —— 不会中止节点运行）

进入后台运行节点的控制台（需要时使用）：```sudo docker exec -it jouleverse-mainnet /j/geth attach /data/mainnet/geth.ipc```

## 选项二：启动记账节点

一条命令清除所有已停止的容器（当遇到提示容器已存在错误时可随时执行）：```sudo docker container prune```

启动记账节点，以下述命令后台运行节点（关闭远程终端后会持续运行）：
``` sudo docker run -v ~/jouleverse-node-20240103:/j -v ~/data:/data --name "jouleverse-mainnet" -p 30311:30311/tcp -p 30311:30311/udp -d ubuntu:20.04 /j/geth --config /j/node-mainnet-miner.toml --snapshot=false --ignore-legacy-receipts --unlock '0xddbe0d8374c6180e1a62249ad5caa7e4b64c0f4c' --password /data/password-mainnet.txt --mine ```

<small>**注：请将 0xddbe0d8374c6180e1a62249ad5caa7e4b64c0f4c 替换为你自己的mainnet.keystore主网签块账户地址。**</small>

确认节点成功运行：```sudo docker ps```

检查后台运行节点的日志（需要时使用）：```sudo docker logs -n 100 -f jouleverse-mainnet```

观察节点运行日志，应该能够找到其他节点并开始同步区块链（日志同上），同时，还应该能看到尝试出块和“未授权的签块者”错误信息，类似：
```
WARN [09-28|12:52:18.033] Block sealing failed                     err="unauthorized signer"
```

日志不断产生，持续同步区块，则说明节点正常运行了！（随时按 Ctrl + C 退出查看日志 —— 不会中止节点运行）

进入后台运行节点的控制台（需要时使用）：```sudo docker exec -it jouleverse-mainnet /j/geth attach /data/mainnet/geth.ipc```

## clique投票方法

与测试网相同。不再赘述。

## 记账节点入网和退网流程【必读】

入网：

启动节点，完整同步区块链 -> 节点群告知节点状况（docker日志截图），确认具备入网条件 -> 向PoS多签钱包转入质押100万WJ -> 节点群告知质押情况 -> 节点群告知节点有关信息 -> 请其他节点投票批准自己节点出块 -> 进行三项检查（clique snapshot, clique status, docker logs），确认已经正常出块 -> 填写登记表 -> 恭喜成功入网！

退网：

请其他节点投票移除自己的节点 -> 检查出块情况，确认自己节点已不在网络中 -> 请PoS多签钱包管理人退回质押的100万WJ -> 关闭节点 -> 成功退网

## 主网节点登记表

开始成功出块后，检查：1. geth控制台 clique.getSnapshot() 2. get控制台 clique.status() 3. docker logs 截图发到节点群，请其他节点检查情况，确保一切正常

确认正常入网后，填写登记表：

https://docs.qq.com/form/page/DTEp2cEdsa0lTelB0


