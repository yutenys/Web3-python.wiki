----**使用说明**----<br>
python3.9环境<br>
1.安装依赖库：pip install -r requirements.txt<br>
2.直接在main.py中执行<br>
3.config.ini文件：<br>
WalletPath：创建钱包的文件存放地址，默认是在data文件下，例如，data/Wallets.csv<br>
EN_WalletPath：加密后钱包的文件存放地址，默认是在data文件下，例如，data/EN_Wallets.csv<br>
DE_WalletPath：解密后钱包的文件存放地址，默认是在data文件下，例如，data/DE_Wallets.csv<br>
IV：加密/解密向量，可以删除，但是一定要保证同一个加密和解密的向量一致，296709cf6f3ed0e179d4a9d1728409bb<br>
4.加密/解密密码要一致，一定要为16位或者16的倍数位
5.account.csv<br>
.必填字段为account,amount，选填为rand(随机金额，格式为xx/xx),add(随机小金额，格式为xx/xx)<br>
.add存在时转账金额为amount+add(随机数)；rand存在时转账金额为rand(随机数))；add,rand都不存在时转账金额为固定的amount，优先级为add > rand > amount<br>
6.API_KEY：api_key<br>
7.IP：api关联的ip，可以去api里面编辑修改<br>
8.SECRET_KEY：api_secret<br>
9.PASSPHRASE：api_password<br>
10.COIN:提取的币种<br>
11.FEE:手续费，去okx上提币页面查看<br>
12.CHAIN:提币的目的链<br>
13.常用chain：<br>
----**ETH**----<br>
ETH-ERC20<br>
ETHK-OKC<br>
ETH-Arbitrum one<br>
ETH-zkSync Lite<br>
ETH-Optimism<br>
*******USDT*******<br>
USDT-ERC20<br>
USDT-OKC<br>
USDT-Arbitrum one<br>
USDT-TRC20<br>
USDT-Optimism<br>
USDT-Ploygon<br>
USDTAvalanche C-Chain<br>
14.指令说明<br>
----**指令说明**----<br>
*输入'1'批量创建钱包<br>
*输入'2'批量加密钱包<br>
*输入'3'批量解密钱包<br>
*输入'4'加密配置文件<br>
*输入'5'解密配置文件<br>
*输入'6'okx批量提现<br>
*输入'7'查询okx余额<br>
*输入'0'或者'h'或者'help'唤出功能说明<br>
***************************<br>
