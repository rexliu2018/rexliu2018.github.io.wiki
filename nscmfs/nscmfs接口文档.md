# nscmfs接口文档

nscmfs-service
-----------
- [nscmfs接口文档](#nscmfs接口文档)
    - [nscmfs-service](#nscmfs-service)
        - [中心仓店铺查询接口](#中心仓店铺查询接口)
            - [接口功能](#接口功能)
            - [接口地址](#接口地址)
            - [请求参数](#请求参数)
            - [返回格式](#返回格式)
            - [返回字段](#返回字段)
            - [备注](#备注)

### 中心仓店铺查询接口
#### 接口功能
> 查询中心仓店铺信息(包含店铺名称 店铺Logo)

#### 接口地址
>`ServiceLocator.getService(ApiRemoteMapService.class,"NSCMFS-storeInfo")`

#### 请求参数
|  参数   |  必选 |        类型         | 默认值 |                       说明                       |
| ------ | ---- | ------------------- | ----- | ----------------------------------------------- |
| reqMsg | ture | Map<String, Object> | null  | 需要传入店铺Code（storeCode）和商户Code（mchCode） |


**请求示例**

```java
        //远程调用
        //店铺Code和商户Code示例 p_centre_store_0000000000_0000000000
        private ApiRemoteMapService service = ServiceLocator.getService(ApiRemoteMapService.class,
            "NSCMFS-storeInfo");
        Map<String, Object> reqMsg = new HashMap<String, Object>();
        reqMsg.put("storeCode", "0000000000");
        reqMsg.put("mchCode", "0000000000");
        Map<String, Object> a = service.execute(reqMsg);

```

#### 返回格式
> Map < String, Object > 

#### 返回字段
|  返回字段  |       字段类型       |                  说明                   |
| --------- | ------------------- | --------------------------------------- |
| resultMap | Map<String, Object> | 返回商户名称和LOGO,结果状态代码和结果信息。 |

**返回示例**

```java
{
    "storeName":"苏宁小店",
    "storeLogo":"https://ss1.bdstatic.com/70cFvXSh_Q1YnxGkpoWK1HF6hhy/it/u=2735633715,2749454924&fm=27&gp=0.jpg",
    resultCode=0, 
    resultMsg=success
}
```

#### 备注

**返回状态**

| 状态代码 | 表示信息 |
| :-----: | :-----: |
|    0    | success  |
|    1    |  fail   |
|  0001   | 参数为空 |
   