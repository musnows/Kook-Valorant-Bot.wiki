## 欢迎您使用阿狸瓦洛兰特商店api

API链接为`val.outpost54.top`。只有这一个链接，其他都不行！

和阿狸机器人一样，**此api后台不会打印任何params参数**。只要链接不被攻击，你的账户密码只有你自己使用的时候看得到！

有任何问题，请用kook和我联系！[kook帮助服务器邀请链接](https://kook.top/gpbTwZ)

## 1.使用示例

~~~
https://val.outpost54.top/shop-img?token=API的密钥&account=账户&passwd=密码
~~~

直接丢浏览器里面打开就行，想看商店直接用这个链接看就行辣，可以浏览器收藏一下哦

可以添加第四个参数`&img_src=图片url`，此参数用于自定义背景图

~~~
https://val.outpost54.top/shop-img?token=API的密钥&account=账户&passwd=密码&img_src=背景图片链接
~~~

自定义背景图示例

~~~
https://val.outpost54.top/shop-img?token=API的密钥&account=账户&passwd=密码&img_src=https://img.kookapp.cn/assets/2022-09/KV5krdRx080qo0f0.jpg
~~~

<img src="https://img.kookapp.cn/assets/2023-01/2Vffq4s9rX1ry0zj.png">

## 2.注意事项

自定义背景图的url请使用国内可以直接访问的图床，如`阿里云OSS/路过图床/白嫖kook的图床`等。否则无法获取到图片链接的内容，api会报错；

请不要把此链接告诉其他没有购入的人，若想帮忙宣传可以直接把**爱发电商店页面**发给他，感谢支持辣！

## 3.开发者接口

如果你是开发者，请使用`/shop-url`来获取`json`格式的结果

~~~
 https://val.outpost54.top/shop-url
~~~

请求方法：`GET`

速率限制：`10r/m`

| params参数 | 说明                  | 是否必填 |
| ---------- | --------------------- | -------- |
| token      | API token             | 是       |
| account    | 拳头账户              | 是       |
| passwd     | 拳头账户密码          | 是       |
| img_src    | 自定义背景图的url链接 | 否       |

结果示例如下。只有`code 0`才是获取正常，`200/400`都是有错误，会返回错误的原因

~~~json
{
    "code": 0, 
    "message": "https://img.kaiheila.cn/attachments/2022-10/12/1GaII87UTd0zk0k0.png", 
    "info": "商店图片获取成功"
}
~~~

由于服务器是个6m小水管，再加上刚开放的时候本地缓存不足，画图耗时长。所以响应很慢，大约10秒。所以，我估摸着也没有开发者愿意用这种慢吞吞的api吧？

好处就是后台包装了**图片处理+riot登录**，你只需要传入账户密码，剩下的交给api解决！

### Python示例代码

~~~python
import requests

url = "https://val.outpost54.top/shop-url"
params = {
    "token":"你的api-token",
    "account": "拳头账户",
    "passwd": "拳头密码",
    "img-src": "https://img.kookapp.cn/assets/2022-09/KV5krdRx080qo0f0.jpg"
}
res = requests.get(url,params=params,verify=False)
print(res.json())
~~~

由于ssl证书原因，您使用的时候可能会遇到下面的报错，请忽略。

~~~
/home/muxue/.local/lib/python3.10/site-packages/urllib3/connectionpool.py:1045: InsecureRequestWarning: Unverified HTTPS request is being made to host 'val.outpost54.top'. Adding certificate verification is strongly advised. See: https://urllib3.readthedocs.io/en/1.26.x/advanced-usage.html#ssl-warnings
  warnings.warn(
~~~

网站使用的是`JOYSSL`提供的ssl证书，直接访问**不会**报不安全。本人很菜，不知道这里的报错是啥原因

可以用下面的办法解除这个报错

~~~python
from urllib3.connectionpool import InsecureRequestWarning
import urllib3
urllib3.disable_warnings(InsecureRequestWarning)
~~~

