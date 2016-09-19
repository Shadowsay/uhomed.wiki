# 公共接口

-   目录
-   1 > 回调接口
    -	1.1 > [开门回调](#开门回调)
       -1.2 > [关门回调](#关门回调)
       -1.3 > [电量回调](#电量回调)
       -1.4 > [门锁状态通知](#门锁状态通知)
-   2 > 维保接口
    -	2.1 > [安装接口（云控主动通知）](#安装接口)
       -2.2 > [报修接口(云控主动通知）](#报修接口)



## 开门回调

	触发场景：
		线上通过系统调用完成开门动作，以门锁打开通知为准。
	  	线下通过密码打开门锁，以门锁打开通知为准。


``` URL: http://api.uhomed.com/callback/lock/standard/notify/open.json ```

请求方式：POST


参数：

| 参数名          | 类型     | 是否必传 | 描述                                    | 长度限制 | 示例                                       |
| ------------ | ------ | ---- | ------------------------------------- | ---- | ---------------------------------------- |
| encrypt      | String | Y    | 请求校验加密密文                              | 32   | md5(md5(privateKey+lockNo))两次            |
| lockNo       | String | Y    | 门锁id                                  | 32   | 483919238101，厂商门锁唯一码                     |
| manner       | String | Y    | 开锁方式                                  | 50   | PASSWD：密码，INSIDE：从内开，DYNAMIC：动态密码，CARD：密码卡，SUPER：接口开启 |
| lockPasswdNo | String | N    | 如果manner取值为密码或卡，则将密码的id传输，如果是内开或超级则为空 | 32   | /                                        |
| openTime     | Long   | Y    | 开门时间，13位标准时间戳                         | 13   | /                                        |
| bizNo        | String | N    | 执行编号                                  | 32   | 如开门接口时传入参数，如不存在则为线下开门                    |

返回数据

```json
{
    "notifyId":"2092109283321398123791813222", //通知id，供task失败时查询使用
    "status":"successful", //失败时为fail
    "message":"处理成功！", //执行描述
    "code":"000000"
}
```

## 关门回调

	触发场景：
		当门锁从开启后关闭时，发起执行此通知

``` URL：http://api.uhomed.com/callback/lock/standard/notify/close.json ```

请求方式：POST
参数：

| 参数名         | 类型     | 是否必传 | 描述       | 长度限制 | 示例                            |
| ----------- | ------ | ---- | -------- | ---- | ----------------------------- |
| encrypt     | String | Y    | 请求校验加密密文 | 32   | md5(md5(privateKey+lockNo))两次 |
| lockNo      | String | Y    | 门锁id     | 32   | 483919238101，厂商门锁唯一码          |
| triggerTime | String | Y    | 触发时间     | 13   | 13位时间戳                        |

返回数据

```json
{
    "notifyId":"2092109283321398123791813222", //通知id，供task失败时查询使用
    "status":"successful", //失败时为fail
    "message":"处理成功！", //执行描述
    "code":"000000"
}
```


​		

## 电量回调
	触发场景：
		门锁电量变更，通知云控，做出相应对公寓方友好的提示

``` URL: http://api.uhomed.com/callback/lock/standard/notify/power.json ```
请求方式：POST

参数：

| 参数名       | 类型      | 是否必传 | 描述               | 长度限制 | 示例                            |
| --------- | ------- | ---- | ---------------- | ---- | ----------------------------- |
| encrypt   | String  | Y    | 请求校验加密密文         | 32   | md5(md5(privateKey+lockNo))两次 |
| lockNo    | String  | Y    | 门锁id             | 32   | 483919238101，厂商门锁唯一码          |
| power     | Integer | Y    | 门锁电量             | 3    | 0-100                         |
| powerTime | Long    | Y    | 获取电量的时间,13为标准时间戳 | 13   | /                             |

返回数据

```json
{
    "notifyId":"2092109283321398123791813222", //通知id，供task失败时查询使用
    "status": "successful", //失败时为fail
    "message": "处理成功！", //执行描述
    "code": "000000"
}
```


## 门锁状态通知
	触发场景：
		当门锁出现网络异常、通讯异常、网关异常、未知异常向云控提示通知。

``` URL: http://api.uhomed.com/callback/lock/standard/notify/status.json ```
请求方式：POST

参数：

| 参数名     | 类型     | 是否必传 | 描述       | 长度限制 | 示例                                       |
| ------- | ------ | ---- | -------- | ---- | ---------------------------------------- |
| encrypt | String | Y    | 请求校验加密密文 | 32   | md5(md5(privateKey+lockNo))两次            |
| lockNo  | String | Y    | 门锁id     | 32   | 483919238101，厂商门锁唯一码                     |
| status  | String | Y    | 门锁状态     | 50   | NORMAL:正常,ABNORMAL:未知异常,COMU_ABNORMAL:通讯异常,RSSI_ABNORMAL:网关异常,NODE_COMU_ABNORMAL:网关通讯异常 |

返回数据

```json
{
    "notifyId":"2092109283321398123791813222", //通知id，供task失败时查询使用
    "status": "successful", //失败时为fail
    "message": "处理成功！", //执行描述
    "code": "000000"
}
```

## 安装接口

	触发场景：
		当云控收到公寓方的用户或平台提出安装需求，我们将通知厂商，将单子进行转发。
	通知特性：
		云控将通知5次（成功则止），频率为（收到公寓方单子，10，30，5h，15h 叠加）

``` URL：接口地址后台自定义 ```

发送参数：

| 参数名            | 类型     | 是否必传 | 描述         | 长度限制 | 示例                                       |
| -------------- | ------ | ---- | ---------- | ---- | ---------------------------------------- |
| encrypt        | String | Y    | 请求校验加密密文   | 32   | md5(md5(privateKey+oddId))两次             |
| oddId          | String | Y    | 单号         | 32   | 2092109283321391321231813222             |
| cityId         | String | Y    | 用户所在城市     | 6    | 330106 规则，330000为省，330100为市，330106为区     |
| address        | String | Y    | 用户所在详细地址   | 100  | 杭州市西湖区文一西路海创园,DES对称加密（DES.decode(privateKey,address)） |
| phone          | String | Y    | 用户联系手机     | 11   | 18358105381,DES对称加密（DES.decode(privateKey,name)） |
| name           | String | Y    | 联系人姓名      | 50   | 李明，DES对称加密（DES.decode(privateKey,name)）  |
| deviceCategory | String | Y    | 设备类型       | 50   | INSIDE_LOCK：内门锁，OUTER_LOCK：外门锁，BLUETOOTH：蓝牙，GATEWAY：网关 |
| userType       | String | Y    | 用户类型       | 20   | PERSONAL:个人，HOTELS：酒店，APARTMENT：公寓，COMPANY：公司,DES对称加密（DES.decode(privateKey,userType)） |
| content        | String | N    | 单子内容用户发送描述 | 300  | /                                        |

返回参数：

```json
{
    "status": "successful" //失败时为fail ，此时触发通知特性，建议添加此参数，否则云控则会通知5次
}
```


处理通知接口：

| 参数名     | 类型     | 是否必传 | 描述       | 长度限制 | 示例                           |
| ------- | ------ | ---- | -------- | ---- | ---------------------------- |
| encrypt | String | Y    | 请求校验加密密文 | 32   | md5(md5(privateKey+oddId))两次 |
| oddId   | String | Y    | 单号       | 32   | 2092109283321391321231813222 |
| reply   | String | N    | 处理情况     | 500  | /                            |

## 报修接口

	触发场景：
		当云控收到公寓方的用户或平台提出维修需求，我们将通知厂商，将单子进行转发。
	通知特性：
		云控将通知5次（成功则止），频率为（收到公寓方单子，3m，5m，30m，1h 叠加）

``` URL：接口地址后台自定义 ```

| 参数名            | 类型     | 是否必传 | 描述       | 长度限制 | 示例                                       |
| -------------- | ------ | ---- | -------- | ---- | ---------------------------------------- |
| encrypt        | String | Y    | 请求校验加密密文 | 32   | md5(md5(privateKey+oddId))两次             |
| oddId          | String | Y    | 单号       | 32   | 2092109283321391321231813222             |
| lockNo         | String | Y    | 门锁唯一编号   | 32   | 厂商门锁唯一编号                                 |
| cityId         | String | Y    | 用户所在城市   | 6    | 330106 规则，330000为省，330100为市，330106为区     |
| address        | String | Y    | 用户所在详细地址 | 100  | 杭州市西湖区文一西路海创园,DES对称加密（DES.decode(privateKey,address)） |
| phone          | String | Y    | 用户联系手机   | 11   | 18358105381,DES对称加密（DES.decode(privateKey,name)） |
| name           | String | Y    | 联系人姓名    | 50   | 李明，DES对称加密（DES.decode(privateKey,name)）  |
| deviceCategory | String | Y    | 设备类型     | 50   | INSIDE_LOCK：内门锁，OUTER_LOCK：外门锁，BLUETOOTH：蓝牙，GATEWAY：网关 |
| userType       | String | Y    | 用户类型     | 20   | PERSONAL:个人，HOTELS：酒店，APARTMENT：公寓，COMPANY：公司,DES对称加密（DES.decode(privateKey,userType)） |

返回参数：

```json
{
    "status": "successful", //失败时为fail ，此时触发通知特性，建议添加此参数，否则云控则会通知5次
    "message":"接收描述",	//如：保质期已过
	"serviceStart":"1474276990713", //报修期限起
	"serviceEnd":"1474276990713" //保修期止
}
```

处理通知接口：

| 参数名     | 类型     | 是否必传 | 描述       | 长度限制 | 示例                           |
| ------- | ------ | ---- | -------- | ---- | ---------------------------- |
| encrypt | String | Y    | 请求校验加密密文 | 32   | md5(md5(privateKey+oddId))两次 |
| oddId   | String | Y    | 单号       | 32   | 2092109283321391321231813222 |
| reply   | String | N    | 处理情况     | 500  | /                            |




​	




