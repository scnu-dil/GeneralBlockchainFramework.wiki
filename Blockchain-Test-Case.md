此页转为test case 设计,请在每个test case 下附上测试截图.

**Test case 1: 数据上传和共享测试**
数据从一个节点或者用户界面上传到某个节点后,数据应可被访问且这个动作的记录应同步到各个节点.

**Test case 2: 用户控制测试**
设置节点A,B,C在一个群组,数据从一个节点A或者用户界面上传到某个节点A后,数据应只可被B,C节点访问且这个动作的记录应同步到B,C节点.(这里我不确定是同步到B,C节点,还是所有节点,小胖确认下)

**Test case 3: 区块链浏览测试**
test case 1 和 2 都应可通过区块链浏览器查询到.

***
**Test case1/2/3描述测试情况可规约为一个事情，通过以下测试步骤得以验证。**

**测试内容说明**：该测试用例通过部署合约，调用set接口实现写数据，随后使用不同节点及区块链浏览器查询该写入数据已验证同群组内节点共识情况。

1）首先在控制台B上部署Helloworld合约：

[group:1]> deploy HelloWorld

记录合约地址为：

0x0524429110a47eb2a7ae88fac2fd3a3e18943902

2）控制台B调用合约，实现写入数据：

[group:1]> call HelloWorld 0x0524429110a47eb2a7ae88fac2fd3a3e18943902 set "hello,scnu,this's test case1"

**_记录交易地址：0x0a1ef3f5ca2d0a2e2d4ceea0056b2c0d27c293b2f7c3a3c433b8f544045ee43e_**

![picture1](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/1.png)

3）在控制台A/B和区块浏览器分别查询该交易，已验证其同群组节点同步性：

[group:1]>getTransactionByHash  0x0a1ef3f5ca2d0a2e2d4ceea0056b2c0d27c293b2f7c3a3c433b8f544045ee43e

![picture2](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/2.png)

![picture3](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/3.png)

![picture4](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/4.png)

由上图所见，两控制台及区块浏览器均能查询得到该合约，且内容一致，区块链同群组同步正常。

***

**Test case 4: 用户上传界面功能测试**
用户可从当前的区块链浏览器的上传按钮成功上传数据.

***
**测试内容说明**：测试通过接口上传文件至区块链。

1）postman输入测试接口地址，method=post方式。点击Body，选择from-data，填写KEY值和VALUE值，点击Send发送http请求。

![picture5](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/5.png)


可通过下方Body查看返回值json串。

![picture6](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/6.png)


2）通过返回值的文件url查看文件。

![picture7](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/7.png)


3）通过区块浏览器查看交易详情。

![picture8](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/8.png)

测试成功！文件成功上传并可成功查看。

***

**Test case 5: 节点扩展同步测试**
先积攒100条记录,当加入新节点后,显示这100条记录可同步到新节点.

***

**测试内容说明**：该条测试需要在原区块链基础上进行节点扩充，并查看节点是否同步链内数据信息。

本次扩充节点选择在机构C扩充一个节点。

1）扩充新节点（于生成节点服务器_机构A_进行。）

（1）创建扩容文件夹，示例中tmp_one_click_expand可以为任意名称，请每次扩容使用新的文件夹

mkdir ~/generator/tmp_one_click_expand/

（2）拷贝链证书及私钥至扩容文件夹

cp  ~/generator/tmp_one_click/ca.* ~/generator/tmp_one_click_expand/

（3）拷贝群组1创世区块group.1.genesis至扩容文件夹

cp  ~/generator/tmp_one_click/group.1.genesis ~/generator/tmp_one_click_expand/

（4）拷贝群组1节点P2P连接文件peers.txt至扩容文件夹

cp  ~/generator/tmp_one_click/peers.txt ~/generator/tmp_one_click_expand/

（5）创建目录并拷贝机构C的证书和私钥

mkdir ~/gener ator/tmp_one_click_expand/agencyA

cp -r ~/generator/tmp_one_click/agencyA/agency_cert ~/generator/tmp_one_click_expand/agencyA

（6）为新节点填写配置文件

`cat > ./tmp_one_click_expand/agencyC/node_deployment.ini << EOF`

`[group]`

`group_id=1`

`[node0] ; Host IP for the communication among peers.`

`; Please use your ssh login IP.`

`p2p_ip=172.24.234.84 ; listening IP for the communication between SDK clients.`

`; This IP is the same as p2p_ip for the physical host.`

`; But for virtual host e.g., VPS servers, it is usually different from p2p_ip.`

`; You can check accessible addresses of your network card.`

`; Please see https://tecadmin.net/check-ip-address-ubuntu-18-04-desktop/ ; for more instructions.`

`rpc_ip=172.24.234.84 channel_ip=0.0.0.0 p2p_listen_port=30303 channel_listen_port=20203 `

`jsonrpc_listen_port=8558 ` 

`EOF`

（7）启用脚本进行新节点的生成

bash ./one_click_generator.sh -e ./tmp_one_click_expand

（8）将扩充节点文件夹发送至服务器

scp 文件路径 root@公网ip


2）控制台将新节点注册为共识节点

（1）查看节点信息

cat ~/tmp_one_click_expand/agencyC/node/node_172.24.234.84_30303/conf/node.nodeid

（2）启动控制台

cd ~/generator/tmp_one_click/agencyC/generator-agency/console && bash ./start.sh 1

![picture9](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/9.png)

（3）使用addSealer添加新节点为共识节点

![picture10](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/10.png)

3）控制台查看共识节点列表

getSealerList

![picture11](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/11.png)

如图所示，已经成功扩充节点，并使之成为共识节点。

4）在新节点配置控制台，查看之前链内交易。例如通过该文档的上半部分的斜体加粗的交易hash码，查询交易详情。

![picture12](https://github.com/scnu-dil/GeneralBlockchainFramework/blob/master/picture/12.png)

***



