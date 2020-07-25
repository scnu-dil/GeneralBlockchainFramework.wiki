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
通过显示的绑定步骤指定测试的平台以及适配器版本
```
user@ubuntu:~/benchmarks$ npx caliper bind --help
Usage:
  caliper bind --caliper-bind-sut fabric --caliper-bind-sdk 1.4.1 --caliper-bind-cwd ./ --caliper-bind-args="-g"

Options:
  --help               Show help  [boolean]
  -v, --version        Show version number  [boolean]
  --caliper-bind-sut   The name of the platform to bind to  [string]
  --caliper-bind-sdk   Version of the platform SDK to bind to  [string]
  --caliper-bind-cwd   The working directory for performing the SDK install  [string]
  --caliper-bind-args  Additional arguments to pass to "npm install". Use the "=" notation when setting this parameter  [string]
```
其中 ，
–caliper-bind-sut ：用于指定需要测试的区块链平台，即受测系统（***S***ystem ***u***nder ***T***est）； –caliper-bind-sdk：用于指定适配器版本； –caliper-bind-cwd：用于绑定caliper-cli的工作目录，caliper-cli在加载配置文件等场合时均是使用相对于工作目录的相对路径； caliper-bind-args：用于指定caliper-cli在安装依赖项时传递给npm的参数，如用于全局安装的-g。

对于基于fisco bcos 的本项目，绑定方式如下
```
npx caliper bind --caliper-bind-sut fisco-bcos --caliper-bind-sdk latest
```
其中需要手动按照https://github.com/FISCO-BCOS/FISCO-BCOS/issues/1248 中的步骤修改代码后方可正常运行。 需要修改的代码文件在node_modules中的@hyperledgercd 中。

待续。。。