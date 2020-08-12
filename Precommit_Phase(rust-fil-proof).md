# Precommit Phase1 + Phase2
## precommit阶段处理过程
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
![](./images/precommit-process.png)
### sdr算法流程图(简略)
![](./images/sdr-calculation.png)
#### sdr算法小结
* 计算部分
```
1. 依赖关系的计算
2. 依赖节点的读取与存储
3. sha256计算
```
* cache
```
所有节点的依赖关系，并行提前算好存在cache中
通过 FIL_PROOFS_MAXIMIZE_CACHING=1 环境变量来开启或关闭
```
* 依赖节点通过prefetch() 优化可以进行预读取
* sha256 计算
```
lotus目前有三个版本的计算
1. sha: sha ni指令集优化后的版本
2. asm: 汇编优化的版本
3. portable: 跨平台的版本
```
#### base nodes 选择流程图(简略)
* 代码位置 storage-proofs/core/benches/drgraph.rs
```
1. 依赖关系使用ChaCha20随机生成算法
2. 生成的依赖节点都是当前节点之前的节点
3. 依赖的节点可以重复
```
![](./images/base-nodes-election.png)
#### expansion nodes 选择流程图(简略)
* 代码位置 storage-proofs/porep/src/stacked/vanilla/graph.rs
```
1. 依赖关系使用Feistel加密算法(充当随机数), 该算法依赖blake2b算法
2. 依赖可能是所有节点
算法实现逻辑在：storage-proofs/core/src/crypto/feistel.rs, 经过3层Feistel结构的运算，可以认为是伪随机
```
![](./images/expansion-nodes-election.png)
#### 单个node的计算过程
```
1. ID信息：replica ID & Node ID
2. base nodes的节点数据
3. expansion nodes的节点数据
4. 长度信息
```
![](./images/sdr-one-node.png)

# 参考链接
* [Deep into SDR algorithm](https://medium.com/@starli/filecoin-deep-into-sdr-algorithm-9c7dcc132875)
* [testnet3中Ssector处理逻辑变化](https://learnblockchain.cn/article/828)