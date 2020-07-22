filecoin有四种实现：
* go-filecoin(Go)
* lotus(Go)
* fuhon(C++)
* forest(Rust)

filecoin节点类型及功能
![](./images/filecoin-nodes.png)

## 使用lotus搭建filecoin私链（MAC）
### 1. 安装依赖
```
brew install go bzr jq pkg-config rustup
```
### 2. 下载代码
```
git clone https://github.com/filecoin-project/lotus.git
cd lotus/
```
### 3. 编译
```
make clean && make all
sudo make install
```
至此，本地源码编译成功
### 4. 启动本地私链
本地私链中存储矿工采用2个sector、每个sector 2KB的模式
1. 为2KB sector编译对应的可执行程序
```
make 2k
```
2. 下载复制证明所需的对应（2KB）参数，用于零知识证明算法Groth
```
./lotus fetch-params 2048
```
3. pre-seal sector
```
./lotus-seed pre-seal --sector-size 2KiB --num-sectors 2
```
4. 创建genesis block并启动client node
```
./lotus-seed genesis new localnet.json
./lotus-seed genesis add-miner localnet.json ~/.genesis-sectors/pre-seal-t01000.json
./lotus daemon --lotus-make-genesis=dev.gen --genesis-template=localnet.json --bootstrap=false
```
5. 在另一个终端执行，导入miner key
```
./lotus wallet import ~/.genesis-sectors/pre-seal-t01000.key
```
6. 初始化存储矿工
```
./lotus-storage-miner init --genesis-miner --actor=t01000 --sector-size=2KiB --pre-sealed-sectors=~/.genesis-sectors --pre-sealed-metadata=~/.genesis-sectors/pre-seal-t01000.json --nosync
```
7. 启动存储矿工
```
./lotus-storage-miner run --nosync
```
### 5. 存取文件
1. 创建一个文件(比如example.txt)，不要超过2KB
2. 将文件导入本地client node，生成文件CID
```
./lotus client import example.txt
```
查看client node导入的文件
```
./lotus client local
```
3. 查找合适的存储矿工及报价（该私链上只有一个存储矿工）
查看存储矿工列表
```
./lotus state list-miners
```
查看某个存储矿工deal
```
./lotus client query-ask  t01000
```
4. 完成deal，将文件给存储矿工
```
./lotus client deal --from=t3vcezgebcviucat5uwnpxp5d4dlc2ggvoxlssk3twktgf3sfvl54g2pen5o3rnckhmafzeims3znfaei6b2zq bafkreiayciipr6ohphbg3iozwidvxxqbe4yc5yhd7sryzgud6wy53ds5hm t01000 0.0000000005 100
```
* `--from`参数从localnet.json获取
* `bafkreiayciipr6ohphbg3iozwidvxxqbe4yc5yhd7sryzgud6wy53ds5hm`为import后返回的CID

查看deal状态
```
./lotus client list-deals
```
5. 获取文件
```
./lotus client retrieve --from=t3vcezgebcviucat5uwnpxp5d4dlc2ggvoxlssk3twktgf3sfvl54g2pen5o3rnckhmafzeims3znfaei6b2zq --miner=t01000 bafkreiayciipr6ohphbg3iozwidvxxqbe4yc5yhd7sryzgud6wy53ds5hm output.txt
```
参数说明同上

6. 查询账户余额
```
./lotus wallet  balance t3vcezgebcviucat5uwnpxp5d4dlc2ggvoxlssk3twktgf3sfvl54g2pen5o3rnckhmafzeims3znfaei6b2zq
```
### 6. 加入新节点（client node）
1. 获取已有网络的创世文件，在另一台机器启动本地节点
```
./lotus daemon --genesis=dev.gen --bootstrap=false
```
其中`dev.gen`为创世文件，在上面步骤`4.4`中由`--lotus-make-genesis=dev.gen`参数指定生成，需要复制到本地

2. 将节点连接已有网络
本地节点启动后，并没有跟原私链没有网络联系，需要手动设置连接
首先，获取原私链节点监听地址。在原私链节点机器执行
```
./lotus net listen

# 返回
/ip4/127.0.0.1/tcp/34313/p2p/12D3KooWSKqoCW56rMN25gZvEaaH4SEq4sgYC39P8ocQSLvEURkW
/ip4/192.168.13.130/tcp/34313/p2p/12D3KooWSKqoCW56rMN25gZvEaaH4SEq4sgYC39P8ocQSLvEURkW
/ip6/::1/tcp/44953/p2p/12D3KooWSKqoCW56rMN25gZvEaaH4SEq4sgYC39P8ocQSLvEURkW
```
选择其中一个本地节点可连通的地址，如`/ip4/192.168.13.130/tcp/34313/p2p/12D3KooWSKqoCW56rMN25gZvEaaH4SEq4sgYC39P8ocQSLvEURkW`

然后，本地节点执行
```
./lotus net connect /ip4/192.168.13.130/tcp/34313/p2p/12D3KooWSKqoCW56rMN25gZvEaaH4SEq4sgYC39P8ocQSLvEURkW
```
连接成功后，lotus daemon开始同步区块.

可以执行`./lotus net peers`查看连接节点
也可以`./lotus sync status`查看同步状态

## lotus常用命令
### Lotus

```text
lotus daemon
```

- 启动 lotus 守护进程

| 参数|说明 |
| -|-  | 
| api| (default: "1234") | 
| genesis | 要用于首个节点运行的创世文件 | 
| genesis-timestamp|设置将要创建的genesis块的时间戳 | 
| bootstrap |(默认开启) | 
| lotus-make-random-genesis| hidden | 
|  genesis-presealed-sectors| hidden| 

### Lotus Storage Miner

```text
lotus-storage-miner run
```

- 启动一个 lotus 挖矿进程

| 参数|说明 | 
| -|- | 
| api value |(default: "2345") | 
| enable-gpu-proving | 允许使用GPU进行挖掘操作(默认开启) | 
| nosync | 不要检查全节点同步状态(默认关闭)| 

```text
lotus-storage-miner init
```

- 初始化挖矿仓库

| 参数|说明 | 
| -|- |  
| actor value |指定已经创建的矿工地址 | 
| create-worker-key |创建单独的worker key (默认关闭) |
| worker value, -w | 使用的 worker key (覆盖 create-worker-key) |
| owner value, -o | 使用的 owner key |
| sector-size |指定要使用的扇区大小(默认值:1073741824) |
| pre-sealed-sectors | 指定一组预密封扇区，用于作为genesis矿机启动 |
| nosync |不检查全节点同步状态 (默认关闭) |
| symlink-imported-sectors | 尝试符号链接到预先密封的扇区，而不是将它们复制到适当的位置(默认关闭) |

```text
lotus-storage-miner info
```

- 打印矿工信息

```text
lotus-storage-miner pledge-sector
```

- 向扇区存储随机数据

```text
lotus-storage-miner sectors
```

- 与扇区进行交互

| 子命令|说明 | 
| -|- |  
| status|通过ID获取扇区密封状态 |
|list|扇区列表 |
|refs |扇区引用列表 |
|update-state | 进阶操作——手动更新扇区状态（可能有助于错误恢复）|

```text
lotus-storage-miner sectors update-state
```

- 进阶操作——手动更新扇区状态（可能有助于错误恢复）

| 参数|说明 | 
| -|- |  
| really-do-it | 请确定你知道你在做什么 |

### Lotus Seal Worker

```text
lotus-seal-worker run
```

- 启动密封进程

| 参数|说明 | 
| -|- |  
| repo value |(默认: "~/.lotus") [$WORKER_PATH] |
| storagerepo | (默认: "~/.lotusstorage") [$LOTUS_STORAGE_PATH] |
| enable-gpu-proving | 允许GPU参与密封 (默认开启) |
| no-precommit | 不执行 precommit (默认关闭) |
| no-commit | 不执行 commit (默认关闭) |

### Lotus Client

> Lotus Client 命令既可用于 Lotus 也可用于 Lotus Storage Miner

```text
lotus auth
```

- RPC 鉴权

| 子命令|说明 | 
| -|- |  
| create-token | 创建PRC鉴权令牌 |

```text
lotus chain
```

- 与 filecoin 区块链进行交互

| 子命令|说明 | 
| -|- |  
| head | 打印链头 |
| getblock | 获取并打印一个块细节 |
| read-obj | 读取对象（原始字节） |
| getmessage | 获取并打印消息（CID） |
| sethead | 手动设置本地节点头 tipset (通常仅用于恢复) |
| list| 查看链的一部分 |
| get| 得到DAG链节点(通过路径) |

```text
lotus client
```

- 进行交易，存储数据，检索数据

| 子命令|说明 | 
| -|- |  
| import | 导入数据 |
| local | 本地本地导入数据列表 | 
| deal | 初始化与矿工的存储交易 |
| find | 从网络查找数据 |
| retrieve | 从网络检索数据 |
| query-ask | 寻找矿工请求 |
| list-deals | 存储市场交易清单 |

```text
lotus fetch-params
```

- 获取验证参数

| 参数|说明 | 
| -|- |  
| proving-params | 用于创建给定大小的证明的参数，即32GiB |

```text
lotus mpool
```

- 信息池

| 子命令|说明 | 
| -|- |  
| pending | 等待的消息 |
| sub| 订阅 mpool |
| stat | mempool 状态 |

```text
lotus net
```

- P2P 网络

| 子命令|说明 | 
| -|- |  
| peers | 打印节点集 |
| connect| 连接到节点 |
| listen |连接地址列表 |
| id | 节点身份 |

```text
lotus paych
```

- 管理支付渠道

| 子命令|说明 | 
| -|- |  
| get | 获取或创建支付通道 |
| list | 本地注册支付通道列表 |
| voucher | 支付通道担保 |

```text
lotus send
```

- 转账
- USAGE: lotus send [command options]

| 参数|说明 | 
| -|- |  
| source | 明确指定账户的资金来源|

```text
lotus state
```

- filecoin链状态

| 子命令|说明 | 
| - | - |
| power | 能力状态 |
| sectors | miner 扇区集 |
| proving | miner 证明集 |
| pledge-collateral | miner 最小抵押 |
| list-actors | 网络中的所有角色 |
| list-miners | 网络中的所有矿工 |
| get-actor | actor 信息 |
| lookup | 查找对应的ID地址 |
| replay | 在一个 tipset 中重播特定消息 |
| sector-size| 查看 miner 的扇区大小 |
| read-state | 查看actor状态(json) |

| 参数|说明 | 
| -|- |
| tipset | 指定tipset的调用方法(传递逗号分隔的cids数组) |

```text
lotus sync
```

- 链同步

| 子命令|说明 | 
| -|- | 
| status | 同步状态 | 
| wait | 等待同步完成 |

```text
lotus wallet
```

- 钱包

| 子命令|说明 | 
| -|- |
| new | 生成钱包 |
| list | 钱包列表 |
| balance | 钱包余额 |
| export | 导出密钥 |
| import | 导入密钥 |
| default | 获取默认钱包 |
| set-default | 设置默认钱包Lotus|