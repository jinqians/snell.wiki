## 使用说明
<details>
   <summary>协议简介[展开查看]</summary>

### 多功能管理菜单使用(仅支持debian/ubuntu)
```bash
bash <(curl -L -s menu.jinqians.com)
```

### snell 一键安装脚本
```bash
sh -c "$(curl -fsSL https://install.jinqians.com)"
```

### Debian/Ubuntu Only
```bash
bash <(curl -L -s snell.jinqians.com)
```
### CentOS/Rocky/AlmaLinux……Only
```bash
bash <(curl -L -s snell-centos.jinqians.com)
```
### Alpine 安装(Docker/Docker Compose)
#### Docker
**当前为snell协议为5.0.1**
```bash
docker run -d --name snell-server \
  --restart unless-stopped \
  --network host \
  -e SNELL_PORT=6160 \
  -e SNELL_PSK=your_psk \
  -e SNELL_VER=v5 \
  jinqians/snell-server:latest
```

#### Docker Compose
**当前为snell协议为5.0.1**
```yaml
services:
  snell:
    image: jinqians/snell-server:latest
    container_name: snell-server
    restart: unless-stopped
    network_mode: host
    environment:
      - SNELL_PORT=6160
      - SNELL_PSK=jinqians.com   # 自定义密钥，留空则自动生成
      - SNELL_VER=v5
    volumes:
      - ./snell-config:/etc/snell
```

#### Alpine 3.18安装
**仅支持Alpine 3.18以下**
```bash
sh -c "$(curl -fsSL https://snell-alpine.jinqians.com)"
```
</details>

## VPS推荐
### IEPL/IPLC
<details>
   <summary>展开查看</summary>

#### [MKCloud](https://www.mkcloud.net/aff.php?aff=20)
[MKCloud](https://www.mkcloud.net/aff.php?aff=20) 2023年创建, 国人商家, 目前主营广港IEPL/广港IX、沪日IPLC/沪日IX/沪港IX、沪美IPLC, 专线均为独立IP套餐, IPLC/IEPL需国内手机号实名认证. 支持支付宝付款，最低配228元/月。<br/>
沪日IEPL测评

#### [Heptasky](https://heptasky.com/aff.php?aff=35)
[HeptaSky](https://heptasky.com/aff.php?aff=35)，国内商家，主要提供IPLC和IEPL服务，目前主营广港IX/广港IEPL(三线V6入口)。<br/>
[前海BGP 深港IEPL测评](https://vps.jinqians.com/heptasky-qhbgp/)
[UCLOUD 广港IEPL测评]()

#### [CloudIPLC](https://www.cloudiplc.com/aff.php?aff=281)
[CloudIPLC](https://www.cloudiplc.com/aff.php?aff=281)成立于2016年，至今已稳定运营10年，背后是上海网鸳网络科技有限公司，注册资金1000万，沪日。其沪日 IPLC 专线 NAT — 上海到东京的专线，实测延迟约 26ms，BGP入口。9折优惠码`welcome `（不适用与IPLC）<br/>

#### 待测评
Heptasky UCLOUD 广港IEPL<br/>
loudIPLC 沪日IPLC NAT<br/>

</details>

### 线路机
<details>
   <summary>展开查看</summary>

#### [大妈(DMIT)](https://www.dmit.io/aff.php?aff=280)
[大妈(DMIT)](https://www.dmit.io/aff.php?aff=280) 成立于2018年, 美籍华人商家, ASN AS906/AS54574. 目前主营中国香港、美国洛杉矶以及日本东京的独立服务器和KVM VPS. 也是搬瓦工(Bandwagonhost)部分机房的上游服务商. 技术实力不错. 支持支付宝、微信、PayPal付款，支持中文客服.<br/>
[DMIT LAX.AN4.EB.WEE测评](https://vps.jinqians.com/dmit-lax-ebwee/)<br/>

#### [绿云 GreenCloud](https://greencloudvps.com/billing/aff.php?aff=9079) CN Premium Optimized Plan
[GreenCloud](https://greencloudvps.com/billing/aff.php?aff=9079) ，绿云，越南商家，网友简称绿帽云，成立于2013年，目前有提供日本、香港、新加坡、越南、美国、欧洲等地区覆盖。支持PayPal付款，不支持退款，管理严格，不允许滥用，重置流量的话需全价，大部分地区不解锁流媒体等本地服务。<br/>
[绿云 电、移GIA CN2｜联通9929 日本测评](https://vps.jinqians.com/greencloud-cnpremium/)<br/>
[绿云 Budget KVM SG DC1-2｜无优化](https://vps.jinqians.com/greencloud-sgdc1/)<br/>

#### [ISIF](https://cloud.isif.net/login?affiliation_code=jinqians)
[ISIF](https://cloud.isif.net/login?affiliation_code=jinqians) 2022年创建, 国人商家, 采用自研面板, 自有ASN AS209554. 目前数据中心有香港、日本、新加坡. 分国际线路, 中国优化线路(China Optimization). 支持PayPal、支付宝、加密货币付款。谨慎购买<br/>
[ISIF香港优化VPS测评](https://vps.jinqians.com/isif-hk-china-optimization/)<br/>

#### 待测评
+ DMIT LAX.AN4.Pro.WEE测评<br/>
+ 狗妈(GoMami)<br/>
+ 搬瓦工<br/>
+ 咸鱼云<br/>

</details>

### 流媒体解锁机
<details>
   <summary>展开查看</summary>
   
#### [Akile](https://akile.io/register?aff_code=03892658-0543-487e-8bfe-7171b26f3287)
[Akile](https://akile.io/register?aff_code=03892658-0543-487e-8bfe-7171b26f3287)，国人商家，主要提供KVM VPS，数据中心有香港HGC、洛杉矶BGP、韩国首尔、日本东京和台湾Hinet。最近通过交易中心检漏一款HKLite-One(Probe)，月付3.99元。<br/>
[Akile HK Lite测评](https://vps.jinqians.com/akile-hklite/)<br/>
[Akile JP Hyper测评](https://vps.jinqians.com/akile-jphyper/)<br/>

#### [ByteVirt](https://bytevirt.com/aff.php?aff=221)
[ByteVirt](https://bytevirt.com/aff.php?aff=221)，国人商家，成立于2023年，主营香港、新加坡、日本、台湾、洛杉矶KVM VPS，针对台湾HINET、马来西亚TMNET、香港HKT有家宽NAT提供、同时巴基斯坦 、埃及 、尼日利亚等地区有入门NAT VPS提供。支持支付宝和加密货币付款。<br/>
[ByteVirt HK Lite测评](https://vps.jinqians.com/bytevirt-hk-lite/)<br/>
[ByteVirt TW Lite测评](https://vps.jinqians.com/bytevirt-tw-lite/)<br/>
[ByteVirt HiNet Lite测评](https://vps.jinqians.com/bytevirt%e5%8f%b0%e6%b9%behinet-nat-1c-512m-2gb-2t500m%e5%a5%97%e9%a4%90%e6%b5%8b%e8%af%84%e8%a7%a3%e9%94%81%e5%a5%88%e9%a3%9echatgpt/)<br/>
</details>

### 落地鸡
<details>
   <summary>展开查看</summary>

#### [DDPS](https://my.ddps.jp/aff.php?aff=123)
[DDPS](https://my.ddps.jp/aff.php?aff=123)是一家注册在美国的日本商家，日本分部地址在大阪府大阪市，2023年12月左右成立，提供高性能或大流量的日本VPS，支持windows系统（无额外收费），支持信用卡和PayPal付款。<br/>
[DDPS 日本 CDN77机房测评](https://vps.jinqians.com/ddps-cdn77/)<br/>

#### 绿云(SG DC1)
[绿云 Budget KVM SG DC1-2｜无优化](https://vps.jinqians.com/greencloud-sgdc1/)<br/>

#### 
</details>