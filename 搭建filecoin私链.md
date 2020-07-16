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
#### 1. 为2KB sector编译对应的可执行程序
```
make 2k
```
#### 2. 下载复制证明所需的对应（2KB）参数，用于零知识证明算法Groth
```
./lotus fetch-params 2048
```
#### 3. pre-seal sector
```
./lotus-seed pre-seal --sector-size 2KiB --num-sectors 2
```
#### 4. 创建genesis block并启动client node
```
./lotus-seed genesis new localnet.json
./lotus-seed genesis add-miner localnet.json ~/.genesis-sectors/pre-seal-t01000.json
./lotus daemon --lotus-make-genesis=dev.gen --genesis-template=localnet.json --bootstrap=false
```
#### 5. 在另一个终端执行，导入miner key
```
./lotus wallet import ~/.genesis-sectors/pre-seal-t01000.key
```
#### 6. 初始化存储矿工
```
./lotus-storage-miner init --genesis-miner --actor=t01000 --sector-size=2KiB --pre-sealed-sectors=~/.genesis-sectors --pre-sealed-metadata=~/.genesis-sectors/pre-seal-t01000.json --nosync
```
#### 7. 启动存储矿工
```
./lotus-storage-miner run --nosync
```
### 5. 存取文件
1. 创建一个文件，不要超过2KB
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