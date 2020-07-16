filecoin有四种实现：
* go-filecoin(Go)
* lotus(Go)
* fuhon(C++)
* forest(Rust)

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
### 
