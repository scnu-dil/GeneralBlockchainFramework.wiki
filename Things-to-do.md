1) 需要安排一个同学记录每一下点击的信息，并存储到数据库和区块链，信息包括点击时间， 谁点击的如果有的话，否则则是游客，点击了哪条数据。

2)研究跨链，调研bcos和其它链的对接，并撰写一个初步的技术方案。

3）根据1）写一个简单的排序模型，后面慢慢优化，目前先按点击量，数据发表的期刊（期刊地位参考letpub），以及单位排名来排序。

4）研究bcos的压测，并基本跑通和撰写一个而初步的技术方案。


跨链技术方案：

我们可以使用WeCross进行链与链直接的资源同步与共享，支持跨链读，跨链写，跨链调用合约等操作。

下图是BCOS与Fabric进行跨链连接的可视化例子：

![image.png](https://upload-images.jianshu.io/upload_images/5786775-c453ee4d2fa66c86.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 搭建Demo

下载脚本

```
cd ~
# 下载，生成demo文件夹
bash <(curl -sL https://github.com/WeBankFinTech/WeCross/releases/download/resources/download_demo.sh)

```

部署

```
cd demo
# 运行部署脚本，耗时10-30分钟左右
bash build.sh # 若出错，可用 bash clear.sh 清理后重试

# 下面是结果展示
[INFO] Success! WeCross demo network is running. Framework:

      FISCO BCOS                    Fabric
     (4node pbft)              (first-network)
   (HelloWeCross.sol)             (abac.go)
           |                          |
           |                          |
    WeCross Router <----------> WeCross Router
(127.0.0.1-8250-25500)      (127.0.0.1-8251-25501)
           | 
           | 
    WeCross Console
    
Start console? [Y/n]
```

## 操作跨链资源

#### 查看资源
```
[WeCross]> listResources
path: payment.bcos.HelloWeCross, type: BCOS2.0, distance: 0
path: payment.fabric.abac, type: Fabric1.4, distance: 1
total: 2

```

#### 查看账户
```
[WeCross]> listAccounts
name: fabric_user1, type: Fabric1.4
name: fabric_default_account, type: Fabric1.4
name: bcos_user1, type: BCOS2.0
name: bcos_default_account, type: BCOS2.0
total: 4
```
#### 操作资源: payment.bcos.HelloWeCross

```
# 调用HelloWeCross合约中的get接口
[WeCross]> call payment.bcos.HelloWeCross bcos_user1 get
Result: [Talk is cheap, Show me the code]
```
#### 写资源

```
# 调用HelloWeCross合约中的set接口
[WeCross]> sendTransaction payment.bcos.HelloWeCross bcos_user1 set Tom
Txhash  : 0x21a412a1eb5239f2da9d40d09d11ce0107a5d82d113f1ecb315f2aa5bd3cc0cd
BlockNum: 2
Result  : [Tom]  // 将Tom给set进去

[WeCross]> call payment.bcos.HelloWeCross bcos_user1 get
Result: [Tom]    // 再次get，Tom已set
```
#### 操作资源：payment.fabric.abac

```
# 调用abac合约中的query接口
[WeCross]> call payment.fabric.abac fabric_user1 query a
Result: [90] // 初次query，a的值为90

# 调用HelloWeCross合约中的set接口
[WeCross]> sendTransaction payment.bcos.HelloWeCross bcos_user1 set Tom
Txhash  : 0x21a412a1eb5239f2da9d40d09d11ce0107a5d82d113f1ecb315f2aa5bd3cc0cd
BlockNum: 2
Result  : [Tom]  // 将Tom给set进去

[WeCross]> call payment.bcos.HelloWeCross bcos_user1 get
Result: [Tom]    // 再次get，Tom已set
```
#### 操作资源：payment.fabric.abac

读资源

```
# 调用abac合约中的query接口
[WeCross]> call payment.fabric.abac fabric_user1 query a
Result: [90] // 初次query，a的值为90
```

写资源

```
# 调用abac合约中的invoke接口
[WeCross]> sendTransaction payment.fabric.abac fabric_user1 invoke a b 10
Txhash  : db44b064c54d4dc97f01cdcd013cae219f7849c329f38ee102853344d8f0004d
BlockNum: 5
Result  : [] 

[WeCross]> call payment.fabric.abac fabric_user1 query a
Result: [80] // 再次query，a的值变成80

# 退出WeCross控制台
[WeCross]> quit # 若想再次启动控制台，cd至WeCross-Console，执行start.sh即可
```
# 总结

Wecross是目前最适合BCOS跨链的技术，支持跨链读取，写入，跨链转账等操作，满足目前大部分等跨链业务需求。
