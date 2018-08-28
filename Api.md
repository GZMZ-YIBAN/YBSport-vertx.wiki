# Api 

本页主要说明了请求的 Api 接口

## 获取可兑换的类型信息
- 接口描述：前台请求，获取生成可兑换类型的按钮
- 请求路径: /
- 请求方式：GET
- 请求参数：
```json
{
    "verify_request" : "加密授权参数",
    "state" : "易班防跨站伪造参数"
}
```
- 返回结果:
```json
{
    "code" : 请求代码,
    "msg"  : "请求结果",
    "data" : {
        list :[{
            "id" : 主键,
            "needSteps" : 需要的步数,
            "getMoney" : 花费的网薪,
            },{
            "id" : 主键,
            "needSteps" : 需要的步数,
            "getMoney" : 花费的网薪,
            }
        ] // 类型数组
    }

}
```


