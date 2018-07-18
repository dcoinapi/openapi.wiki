# OpenApi

## 文档

* [HttpApi Docs](https://github.com/dcoinapi/openapi/wiki/HttpApi) 
* [WebSocket Docs](https://github.com/dcoinapi/openapi/wiki/WebSocket)
* [Python Demo](https://github.com/dcoinapi/openapi/tree/master/REST-Python2.7)


## 签名说明

请求参数按照字典排序，然后以keyvalue的形式拼接成字符串string，最后sign=MD5(string+secretKey)。注意：如果请求参数中value为NULL的
情况，则在拼接字符串时不计入签名字符串。
>例如：

参数如下：
```
{
    country = 86;
    mobile = 15882133579;
    password = 654321zz;
    time = 1516007245;
}
```
拼接完成后：

```
string = country86mobile15882133579password654321zztime1516007278
sign=MD5(string+secretKey)
```

### 请求格式
- post请求参数采用表单格式提交数据
content-type:application/x-www-form-urlencoded

- get请求格式如下：
http://url/open/api/get_records?symbol=ltcbtc&period=10min

### 返回格式

| 参数 | 参数类型 | 必有 | 说明 |
| --- | -------- |:---:| ---:|
| code | int | `true` | 错误码，0为成功，其他失败 |
| msg | string | `true` | 错误信息 |
| data | struct | flase | 返回数据，具体见各请求 |
