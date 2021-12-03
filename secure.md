# 安全、国密

## 证书文件

### 查看

* Windows
  ```cmd
  certutil.exe -dump filename.pfx
  ```

* Linux
  ```sh
  # Check a Certificate Signing Request (CSR)
  openssl req -text -noout -verify -in CSR.csr

  # Check a private key
  openssl rsa -in privateKey.key -check

  # Check a certificate
  openssl x509 -in certificate.crt -text -noout

  # Check a PKCS#12 file (.pfx .p12)
  openssl pkcs12 -info -in keyStore.pfx
  openssl pkcs12 -info -in keyStore.p12
  ```

### 转换

```sh
# Convert a DER file (.crt .cer .der) to PEM
openssl x509 -inform der -in certificate.cer -out certificate.pem

# Convert a PEM file to DER
openssl x509 -outform der -in certificate.pem -out certificate.der

# Convert a PKCS#12 file (.pfx .p12) containing a private key and certificates to PEM
# You can add -nocerts to only output the private key or add -nokeys to only output the certificates.
openssl pkcs12 -in keyStore.pfx -out keyStore.pem -nodes

openssl pkcs12 -in yourP12File.pfx -nocerts -out privateKey.pem -nodes

openssl pkcs12 -in yourP12File.pfx -clcerts -nokeys -out publicCert.pem

# Convert a PEM certificate file and a private key to PKCS#12 (.pfx .p12)
openssl pkcs12 -export -out certificate.pfx -inkey privateKey.key -in certificate.crt -certfile CACert.crt

# Convert PKCS#12 key to PKCS#8
openSSL pkcs8 -in NewName.pem -topk8 -nocrypt -out YourCertName.pk8
```

``-----BEGIN PRIVATE KEY-----``是``PKCS#8``格式，在内容中描述密钥类型，``-----BEGIN RSA PRIVATE KEY-----``是``PKCS#1``格式。

```sh
# PKCS#8 to PKCS#1
openssl rsa -in newkey.pem -out newkey.pem
```

### 操作

```sh
# Generate a new private key and Certificate Signing Request
openssl req -out CSR.csr -new -newkey rsa:2048 -nodes -keyout privateKey.key

# Generate a self-signed certificate (see How to Create and Install an Apache Self Signed Certificate for more info)
openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 -keyout privateKey.key -out certificate.crt

# Generate a certificate signing request (CSR) for an existing private key
openssl req -out CSR.csr -key privateKey.key -new

# Generate a certificate signing request based on an existing certificate
openssl x509 -x509toreq -in certificate.crt -out CSR.csr -signkey privateKey.key

# Remove a passphrase from a private key
openssl rsa -in privateKey.pem -out newPrivateKey.pem
```
 
### 调试

```sh
# Check an MD5 hash of the public key to ensure that it matches with what is in a CSR or private key
openssl x509 -noout -modulus -in certificate.crt | openssl md5
openssl rsa -noout -modulus -in privateKey.key | openssl md5
openssl req -noout -modulus -in CSR.csr | openssl md5

# Check an SSL connection. All the certificates (including Intermediates) should be displayed
openssl s_client -connect www.paypal.com:443
```

## 证书格式

### 标识串

* ``<openssl/pem.h>``

  ```c
  #define PEM_STRING_X509_OLD     "X509 CERTIFICATE"
  #define PEM_STRING_X509         "CERTIFICATE"
  #define PEM_STRING_X509_PAIR    "CERTIFICATE PAIR"
  #define PEM_STRING_X509_TRUSTED "TRUSTED CERTIFICATE"
  #define PEM_STRING_X509_REQ_OLD "NEW CERTIFICATE REQUEST"
  #define PEM_STRING_X509_REQ     "CERTIFICATE REQUEST"
  #define PEM_STRING_X509_CRL     "X509 CRL"
  #define PEM_STRING_EVP_PKEY     "ANY PRIVATE KEY"
  #define PEM_STRING_PUBLIC       "PUBLIC KEY"
  #define PEM_STRING_RSA          "RSA PRIVATE KEY"
  #define PEM_STRING_RSA_PUBLIC   "RSA PUBLIC KEY"
  #define PEM_STRING_DSA          "DSA PRIVATE KEY"
  #define PEM_STRING_DSA_PUBLIC   "DSA PUBLIC KEY"
  #define PEM_STRING_PKCS7        "PKCS7"
  #define PEM_STRING_PKCS7_SIGNED "PKCS #7 SIGNED DATA"
  #define PEM_STRING_PKCS8        "ENCRYPTED PRIVATE KEY"
  #define PEM_STRING_PKCS8INF     "PRIVATE KEY"
  #define PEM_STRING_DHPARAMS     "DH PARAMETERS"
  #define PEM_STRING_DHXPARAMS    "X9.42 DH PARAMETERS"
  #define PEM_STRING_SSL_SESSION  "SSL SESSION PARAMETERS"
  #define PEM_STRING_DSAPARAMS    "DSA PARAMETERS"
  #define PEM_STRING_ECDSA_PUBLIC "ECDSA PUBLIC KEY"
  #define PEM_STRING_ECPARAMETERS "EC PARAMETERS"
  #define PEM_STRING_ECPRIVATEKEY "EC PRIVATE KEY"
  #define PEM_STRING_PARAMETERS   "PARAMETERS"
  #define PEM_STRING_CMS          "CMS"
  ```

## SSL、TLS协议

### SSL、TLS协议文本

https://tools.ietf.org/html/rfc5246

### TLS extension type

* http://www.iana.org/assignments/tls-extensiontype-values/tls-extensiontype-values.xhtml

## 用``easy-rsa``自建证书链

参考： https://github.com/OpenVPN/easy-rsa/blob/master/README.quickstart.md

1. 建立一个工作目录

1. 拷贝``easy-rsa``的``vars``、``openssl-1.0.cnf``和``x509-types``到工作目录

1. 创建pkt
   ```sh
   easyrsa init-pki
   ```

1. 创建CA证书
   ```sh
   easyrsa build-ca
   ```

   需要输入密码进行保护。

1. 创建证书请求
   ```sh
   easyrsa gen-req mobile1 nopass
   ```
   NOTE: ``nopass``选项可以不要求输入证书密码

   生成网站证书
   ```sh
   easyrsa sign-req client mobile1
   ```

1. 签发证书
   ```sh
   easyrsa sign-req client mobile1
   ```

1. 生成DH参数
   ```sh
   easyrsa gen-dh
   ```

## 国家标准

在2021年3月，国家市场监管总局、国家标准化管理委员会发布公告，正式发布国家标准GB/T39786-2021《信息安全技术信息系统密码应用基本要求》（以下简称GB/T 39786），该标准于2021年10月1日起实施。

* [国家标准 GBT 39786-2021《信息安全技术信息系统密码应用基本要求》解读](https://www.freebuf.com/company-information/291267.html)
* [密评行标升国标，有哪些变化？](https://www.secrss.com/articles/30135)

GB/T 39786框架下的系列密码应用标准

GB/T 39786是信息系统密码应用的纲领性、框架性标准，但是由于各行业和各领域的信息系统存在不同的复杂性，所以很难用一个统一的标准去要求所有信息系统的密码应用。

2018年GM/T 0054发布后，密码行业标准化委员会陆续制订发布了一批针对具体应用场景的密码应用技术要求和指南。随着GB/T 39786的发布，这些标准在将来可能要做少许适应性修订，具体标准如下所示：

* GB/T38541——2020信息安全技术电子文件密码应用指南
* GM/T 0096—-2020射频识别防伪系统密码应用指南
* GB/T 39786——2021信息安全技术信息系统密码应用基本要求
* GM/T 0070—2019电子保单密码应用技术要求
* GM/T 0072—2019远程移动支付密码应用技术要求
* GM/T 0073—2019手机银行信息系统密码应用技术要求
* GM/T0074—2019 网上银行密码应用技术要求
* GM/T0075—2019银行信贷信息系统密码应用技术要求
* GM/T0076—2019银行卡信息系统密码应用技术要求
* GM/T 0077——2019银行核心信息系统密码应用技术要求
* GM/T 0095—2020电子招投标密码应用技术要求
* GM/T 0100—2020人工确权型数字签名密码应用技术要求

## 中华人民共和国密码行业标准

* https://github.com/GmSSL/documents

| 编号           | 标题                                                  |
|----------------|-------------------------------------------------------|
| GM/T 0001-2012 | 祖冲之序列密码算法                                    |
| GM/T 0002-2012 | SM4分组密码算法(原SMS4分组密码算法)                   |
| GM/T 0003-2012 | SM2椭圆曲线公钥密码算法                               |
| GM/T 0004-2012 | SM3密码杂凑算法                                       |
| GM/T 0005-2012 | 随机性检测规范                                        |
| GM/T 0006-2012 | 密码应用标识规范                                      |
| GM/T 0008-2012 | 安全芯片密码检测准则                                  |
| GM/T 0009-2012 | SM2密码算法使用规范                                   |
| GM/T 0010-2012 | SM2密码算法加密签名消息语法规范                       |
| GM/T 0011-2012 | 可信计算 可信密码支撑平台功能与接口规范               |
| GM/T 0012-2012 | 可信计算 可信密码模块接口规范                         |
| GM/T 0013-2012 | 可信计算 可信密码模块符合性检测规范                   |
| GM/T 0014-2012 | 数字证书认证系统密码协议规范                          |
| GM/T 0015-2012 | 基于SM2密码算法的数字证书格式规范                     |
| GM/T 0016-2012 | 智能密码钥匙密码应用接口规范                          |
| GM/T 0017-2012 | 智能密码钥匙密码应用接口数据格式规范                  |
| GM/T 0018-2012 | 密码设备应用接口规范                                  |
| GM/T 0019-2012 | 通用密码服务接口规范                                  |
| GM/T 0020-2012 | 证书应用综合服务接口规范                              |
| GM/T 0021-2012 | 动态口令密码应用技术规范                              |
| GM/T 0022-2014 | IPSec VPN技术规范                                     |
| GM/T 0023-2014 | IPSec VPN 网关产品规范                                |
| GM/T 0024-2014 | SSL VPN技术规范                                       |
| GM/T 0025-2014 | SSL VPN 网关产品规范                                  |
| GM/T 0026-2014 | 安全认证网关产品规范                                  |
| GM/T 0027-2014 | 智能密码钥匙技术规范                                  |
| GM/T 0028-2014 | 密码模块安全技术要求                                  |
| GM/T 0029-2014 | 签名验签服务器技术规范                                |
| GM/T 0030-2014 | 服务器密码机技术规范                                  |
| GM/T 0031-2014 | 安全电子签章密码技术规范                              |
| GM/T 0032-2014 | 基于角色的授权管理与访问控制技术规范                  |
| GM/T 0033-2014 | 时间戳接口规范                                        |
| GM/T 0034-2014 | 基于SM2密码算法的证书认证系统密码及其相关安全技术规范 |
| GM/T 0035-2014 | 射频识别系统密码应用技术要求                          |
| GM/T 0036-2014 | 采用非接触卡的门禁系统密码应用技术指南                |
| GM/T 0037-2014 | 证书认证系统检测规范                                  |
| GM/T 0038-2014 | 证书认证密钥管理系统检测规范                          |
| GM/T 0039-2015 | 密码模块安全检测要求                                  |
| GM/T 0040-2015 | 射频识别标签模块密码检测准则                          |
| GM/T 0041-2015 | 智能IC卡密码检测规范                                  |
| GM/T 0042-2015 | 三元对等密码安全协议测试规范                          |
| GM/T 0043-2015 | 数字证书互操作检测规范                                |
| GM/T 0044-2016 | SM9标识密码算法                                       |
| GM/T 0045-2016 | 金融数据密码机技术规范                                |

## OAEP（Optimal Asymmetric Encryption Padding，最优非对称加密填充）

* [中文维基](https://zh.wikipedia.org/wiki/%E6%9C%80%E4%BC%98%E9%9D%9E%E5%AF%B9%E7%A7%B0%E5%8A%A0%E5%AF%86%E5%A1%AB%E5%85%85)
* [英文维基](https://en.wikipedia.org/wiki/Optimal_asymmetric_encryption_padding)

在密码学中，最优非对称加密填充（英语：Optimal Asymmetric Encryption Padding，缩写：OAEP）是一种经常与RSA加密一起使用的填充方案。OAEP 由 Mihir Bellare 和 Phillip Rogaway 发明，随后在 PKCS#1 v2 和 RFC 2437中得到标准化。

OAEP 算法是费斯妥密码的一种形式，它使用一对随机预言 G 和 H 在进行非对称加密之前处理明文。OAEP 与任何安全的陷门单向置换 f 结合使用在随机预言模型中被证明是一种在选择明文攻击（IND-CPA）下语义安全的组合方案。当使用某些陷门置换（如 RSA）实现时，OAEP 也被证明可以抵抗选择密文攻击。OAEP 可用于构建全有或全无转换（all-or-nothing transform）。

OAEP 满足以下两个目标：

* 添加随机性元素，这可用于将确定性加密方案（如传统 RSA）转变为概率加密方案。
* 通过确保无法反转陷门单向置换 f {\displaystyle f} f，从而无法恢复明文的任何部分，来防止密文的部分解密（或造成其他信息泄漏）。

