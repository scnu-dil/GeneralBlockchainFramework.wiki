# caliper 压力测试工具 使用方法
参考文章地址 
> https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/manual/caliper.html#id5

## 环境要求

### 操作系统
Ubuntu >= 16.04 ,Centos >=7,Macos>=10.14

### 基础软件
python 2.7，make,g++, gcc , git

### Nodejs 
nodejs > 8，
建议使用nvm 安装环境

```# 安装nvm
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
# 加载nvm配置
source ~/.$(basename $SHELL)rc
# 安装Node.js 8
nvm install 8
# 使用Node.js 8
nvm use 8
```

## Caliper 部署

###  建立工作目录
```mkdir benchmarks && cd benchmarks```
### npm 初始化
```npm init```
### 安装caliper-cli
```npm install --only=prod @hyperledger/caliper-cli@0.2.0```
### 验证安装
```
npx caliper --version
# 如若成功 会打印相应版本信息 v0.2.0

```
## Caliper 绑定

