# Precommit Phase1 + Phase2
## precommit阶段处理过程
![](./images/precommit-process.png)
* Phase1 ：
```
1）计算原始数据的merkle树 (二叉树, sha256 hash计算)
2）label, 也就是SDR的计算。原始数据的merkle树(tree _d),树根为comm_d
```
* Phase2：
```
1）column hash:每层的同一个编号的node数据,组合在一起后的hash的结果就是column hash的计算结果
2) 针对column hash的计算结果生成merkle树 (八叉树, poseidon hash 计算)
3）针对label的计算结果,再做一次encoding,生成merkle树 (八叉树, poseidon hash 计算)
```
### column hash 计算处理过程
![](./images/column_hash.png)
```
代码逻辑大体上就是两个线程:读取layer的数据，column排序; GPU处理。
每次batch的节点个数默认是400000，也就是135M左右。
在column计算完成后，GPU构造Merkle树。
```
### replica 计算处理过程
![](./images/column_hash.png)
```
Replica是最后一层layer的数据和原始数据编码之后的结果。
每次Encoding一部分Replica，通过channel送给GPU（构造Merkle树）。
每次batch的节点个数默认是700000，也就是22M左右。
```
### Merkle树的构造
Coming soon

### sdr算法流程图(简略)
![](./images/sdr-calculation.png)

#### 单个node的计算过程
![](./images/sdr-one-node.png)
```
1. ID信息：replica ID & Node ID
2. base nodes的节点数据
3. expansion nodes的节点数据
4. 长度信息
```

#### base nodes 依赖节点确定流程图
![](./images/base-nodes-election.png)
* 代码位置 storage-proofs/core/benches/drgraph.rs
```
1. 依赖关系使用ChaCha20随机生成算法
2. 生成的依赖节点都是当前节点之前的节点
3. 依赖的节点可以重复
```

#### expansion nodes 依赖节点确定流程图
![](./images/expansion-nodes-election.png)
* 代码位置 storage-proofs/porep/src/stacked/vanilla/graph.rs
```
1. 依赖关系使用Feistel加密算法(充当随机数), 该算法依赖blake2b算法
2. 依赖可能是所有节点
算法实现逻辑在：storage-proofs/core/src/crypto/feistel.rs, 经过3层Feistel结构的运算，可以认为是伪随机
```

### 资源占用 (32g的sector为例)
* cpu
```
1. 依赖关系的计算
2. 依赖节点的读取与存储
3. sha256计算
   — 原始数据占用32gb, 每层都切分为1 000 000 000节点
   — 11层数据的sha256算法次数约为 480亿次
   在Intel的CPU上，整个11层计算需要30多个小时。
   在AMD TR 3970x CPU上，整个11层计算大约需要4个小时
4. 树的生成
```
* 硬盘(32g的sector)
```
原始数据 - 32G
原始数据Merkle - 32G
P1 layer - 32*11G
P2 - Column Hash  & tree_c - 32*2 G
P2 - Replica & tree_r_last - 32G + 9.2M*8
```
* 内存
```
两层layer数组(32g*2)
图、树(?)
```
* 持久化：
```
Replica的数据和tree_r_last的数据(PoSt中使用)
对应的tree_r_last分成了8棵子树，每棵子树是8叉树，默认存储的时候，忽略了最低的两层;每棵子树的存储数据为4G*0.00223 = 9.13M
```

* cache
```
通过 FIL_PROOFS_MAXIMIZE_CACHING=1 环境变量来开启或关闭
所有节点的依赖关系，可并行提前算好存在cache中
```
* 依赖节点通过prefetch() 优化可以进行预读取
* sha256 计算
```
lotus目前有三个版本的计算
1. sha: sha ni指令集优化后的版本
2. asm: 汇编优化的版本
3. portable: 跨平台的版本
```

## uml类
![](./images/Rust-fil-proof_uml.png)
```
主要代码路径：
storge-proofs/porep/src
storge-proofs/core/src
```

# 参考链接
* [Deep into SDR algorithm](https://medium.com/@starli/filecoin-deep-into-sdr-algorithm-9c7dcc132875)
* [testnet3中Ssector处理逻辑变化](https://learnblockchain.cn/article/828)