# 在 Hubstudio 中配置 JTProxy 代理

[JTProxy 官网](https://jtproxy.com/?github) · [教程目录](../README.md)

[获取动态住宅代理](#动态住宅代理) · [获取静态 ISP 代理](#静态-isp-代理) · [直接配置浏览器](#配置浏览器)

### 1. 选择已开通的产品

[登录 JTProxy 用户中心](https://jtproxy.com/login)，打开「概览」。

- 动态住宅代理　点击「我的套餐」。
- 静态 ISP 代理　点击「我的 IP」。

![选择已开通的产品](../images/jtproxy-01.png)

## 动态住宅代理

### 2. 查看套餐

在「我的套餐」中查看[动态住宅代理](https://jtproxy.com/zh-CN/products/residential/?github)的到期日期和剩余流量。确认套餐可用后，点击「代理使用」。如需增加流量，可查看[动态住宅套餐](https://jtproxy.com/zh-CN/pricing/residential/?github)。

![查看套餐](../images/jtproxy-02.png)

### 3. 选择账号密码认证

在「Authentication method」中选择「Username and password」，然后在「Authentication accounts」中选择要使用的代理账号。

![选择账号密码认证](../images/jtproxy-03.png)

### 4. 设置地区和会话

在「Proxy targeting」中依次选择国家或地区、州或省、城市。我们以[美国加利福尼亚州](https://jtproxy.com/zh-CN/network/locations/united-states/?github)的阿纳海姆市为例。

在「Session type」中选择「Rotating」可按请求轮换 IP。需要保持同一会话时，选择「Sticky」，再填写会话时长。图中以 120 分钟为例。

![设置地区和会话](../images/jtproxy-04.png)

### 5. 复制动态住宅代理参数

选择「Host:port」，将「Endpoint count」设为 `1`，在「Generated format」中选择 `hostname:port:username:password`。点击「Endpoint output list」下的「Copy all」复制整行，也可点击左侧各字段旁的复制图标。

格式示例　`proxy.myjtip.com:7788:Username:password`

![复制动态住宅代理参数](../images/jtproxy-05.png)

`Username` 和 `password` 是占位符。修改地区或会话后，请重新复制完整的「Proxy username」，保留所有参数。复制完成后，[直接配置浏览器](#配置浏览器)。

## 静态 ISP 代理

### 6. 选择静态 IP

在「我的 IP」中找到已开通的[静态 ISP 代理](https://jtproxy.com/zh-CN/products/static-isp/?github)，记下分配的出口 IP，点击「代理使用」。如需其他地区，可查看[静态 ISP 价格与库存](https://jtproxy.com/zh-CN/pricing/static-isp/?github)。

![选择静态 IP](../images/jtproxy-06.png)

### 7. 核对线路和协议

在「静态 IP」中选中刚才的地址，选择已开通的代理协议。核对右侧显示的地区与线路。

![核对线路和协议](../images/jtproxy-07.png)

### 8. 复制连接信息

复制右侧的代理链接。格式为 `协议://账号:密码@主机:端口`。在浏览器里单独选择协议，将 `@` 前的账号、密码和后面的主机、端口分别填入对应字段。

![复制连接信息](../images/jtproxy-08.png)

请使用自己账户中的连接信息。示例地址无法连接，完整链接和二维码请勿分享。

## 配置浏览器

### 9. 新建环境

打开 Hubstudio，依次点击「环境」「我的环境」「新建环境」。

![新建环境](../images/hubstudio-09.png)

### 10. 填写环境名称

在「基础设置」中填写环境名称，例如「财务系统」。

![填写环境名称](../images/hubstudio-10.png)

### 11. 选择自定义代理

点击左侧「代理信息」，在「代理方式」中选择「自定义」。在「代理类型」中选择 JTProxy 提供的协议。

![选择自定义代理](../images/hubstudio-11.png)

四段式连接信息不含协议。第 3 步的测试命令在 `-x` 后使用 `https://`，对应 HTTPS 代理。请按自己后台显示的协议选择，端口以「Port」为准。

### 12. 填写代理信息

在「代理主机」栏粘贴从 JTProxy 复制的四段式连接信息。若未自动填入其余三项，请按下表逐项填写。

| Hubstudio 字段 | JTProxy 后台 | 动态住宅示例 |
| --- | --- | --- |
| 代理主机 | Host | `proxy.myjtip.com` |
| 代理端口 | Port | `7788` |
| 代理账号 | Proxy username | `Username` |
| 代理密码 | Password | `password` |

请将 `Username` 和 `password` 换成后台生成的完整代理用户名和密码。静态 ISP 的四项信息均以第 8 步复制的链接为准。

![填写代理信息](../images/hubstudio-12.png)

### 13. 检查代理并保存

点击页面下方的「检查代理」。出现「连接测试成功」后，点击左下角的「完成」。

![检查代理并保存](../images/hubstudio-13.png)

### 14. 打开环境

返回「我的环境」，找到刚创建的环境，点击右侧的「打开」。

![打开环境](../images/hubstudio-14.png)

### 15. 核对出口 IP

在环境检测页查看绿色标记旁的 IP 地址，并核对下方的国家或地区。

![核对出口 IP](../images/hubstudio-15.png)

- **动态住宅代理**　核对出口地区。使用轮换模式时，前后两次检测的 IP 可能不同。
- **静态 ISP 代理**　将出口 IP 与 JTProxy「我的 IP」中分配的地址逐位比对。

## 将出口 IP 加入白名单

如果业务系统设置了 IP 白名单，我们建议先核对环境的实际出口 IP，再将该地址添加到业务系统的白名单。 [查看企业固定出口 IP方案](https://jtproxy.com/zh-CN/solutions/enterprise-access/?github)

## 连接失败时如何排查

先核对协议和端口，再重新复制同一组代理账号与密码。若检测通过后出口仍不符，请确认打开的是刚保存的环境。

[连接排查](https://jtproxy.com/zh-CN/resources/help/first-check/?github) · [联系我们](https://jtproxy.com/zh-CN/contact/?github) · [JTProxy 官网](https://jtproxy.com/?github)

<details>
<summary>截图来源与适用范围</summary>

第 3 至 5 步为 JTProxy 后台截图，账号和密码已脱敏。第 1、2、6 至 8 步使用用户中心预览图。第 9 至 15 步的截图来自 Hubstudio 官方文档。检测结果为厂商示例，我们尚未使用 JTProxy 线路完成全流程验证。

- [第 9、10、11、12、13、14、15 步](https://support-orig.hubstudio.cn/645e/2879)

JTProxy 代理服务不支持在中国大陆地区使用。

</details>
