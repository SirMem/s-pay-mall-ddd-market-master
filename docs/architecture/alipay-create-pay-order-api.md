# createPayOrder 接口文档

## 目标

本文档用于给前端联调同学说明 `createPayOrder` 接口的调用方式、请求参数、响应结构以及大概的服务端调用链，便于接入支付下单能力。

该接口位于支付域入口 `AliPayController#createPayOrder`，主要用于根据商品和营销参数创建支付单，并返回支付宝支付表单内容。

## 接口基本信息

- 请求方式：`POST`
- 请求路径：`/api/v1/alipay/create_pay_order`
- Controller：`s-pay-mall-ddd-trigger/src/main/java/cn/bugstack/trigger/http/AliPayController.java`
- 方法：`AliPayController#createPayOrder`
- 请求体：`CreatePayRequestDTO`
- 响应体：`Response<String>`

## 请求参数

请求体定义见 `s-pay-mall-ddd-api/src/main/java/cn/bugstack/api/dto/CreatePayRequestDTO.java`。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `userId` | `String` | 是 | 用户 ID。代码注释说明实际场景通常可由登录态获取。 |
| `productId` | `String` | 是 | 商品编号。 |
| `teamId` | `String` | 否 | 拼团队伍 ID。为空表示首次开团，不为空表示参与已有团。 |
| `activityId` | `Long` | 拼团场景必填 | 活动 ID，来自前序拼团试算结果。 |
| `marketType` | `Integer` | 是 | 营销类型。`0` 表示无营销，`1` 表示拼团营销。默认值为 `0`。 |

### marketType 枚举说明

枚举定义见 `s-pay-mall-ddd-domain/src/main/java/cn/bugstack/domain/order/model/valobj/MarketTypeVO.java`。

| 值 | 枚举 | 含义 |
| --- | --- | --- |
| `0` | `NO_MARKET` | 无营销 |
| `1` | `GROUP_BUY_MARKET` | 拼团营销 |

如果传入非 `0/1` 的值，`MarketTypeVO.valueOf` 会直接抛出运行时异常。

## 请求示例

### 1. 普通下单（无营销）

```json
{
  "userId": "10001",
  "productId": "100001",
  "teamId": null,
  "activityId": null,
  "marketType": 0
}
```

### 2. 拼团下单（首次开团）

```json
{
  "userId": "10001",
  "productId": "100001",
  "teamId": null,
  "activityId": 100123,
  "marketType": 1
}
```

### 3. 拼团下单（参与已有团）

```json
{
  "userId": "10001",
  "productId": "100001",
  "teamId": "TEAM_001",
  "activityId": 100123,
  "marketType": 1
}
```

## 响应结构

通用响应结构见 `s-pay-mall-ddd-api/src/main/java/cn/bugstack/api/response/Response.java`。

```json
{
  "code": "0000",
  "info": "成功",
  "data": "<form id='alipay_submit' ...>...</form>"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `code` | `String` | 响应码。成功通常为 `0000`。 |
| `info` | `String` | 响应说明。 |
| `data` | `String` | 支付表单字符串。 |

### data 字段特别说明

本接口返回的 `data` **不是普通 JSON 对象，也不是结构化支付结果对象**。

`data` 的实际来源是支付宝 SDK `pageExecute(request).getBody()` 返回的表单内容，代码位于：

- `s-pay-mall-ddd-domain/src/main/java/cn/bugstack/domain/order/service/OrderService.java`

也就是说，前端收到的 `data` 是一段支付宝支付页面表单字符串，通常需要按“表单直出 / 注入页面后自动提交”的方式处理，不能按普通对象字段进行解构。

## 成功/失败响应示例

### 成功响应

```json
{
  "code": "0000",
  "info": "成功",
  "data": "<form id='alipay_submit' name='alipay_submit' action='https://openapi-sandbox.dl.alipaydev.com/gateway.do?...'>...</form><script>document.forms['alipay_submit'].submit();</script>"
}
```

### 失败响应

```json
{
  "code": "9999",
  "info": "未知异常",
  "data": null
}
```

## 服务端大概调用链

### 概览调用链

```text
AliPayController#createPayOrder
    -> IOrderService#createOrder
        -> AbstractOrderService#createOrder
            -> IOrderRepository#queryUnPayOrder
            -> IProductPort#queryProductByProductId
            -> IOrderRepository#doSaveOrder
            -> IProductPort#lockMarketPayOrder        (仅拼团营销场景)
            -> OrderService#doPrepayOrder
                -> AlipayClient#pageExecute
                -> IOrderRepository#updateOrderPayInfo
```

### 调用链说明

1. `AliPayController#createPayOrder` 接收前端请求，并将 `CreatePayRequestDTO` 转换为 `ShopCartEntity`。
2. `AbstractOrderService#createOrder` 会优先查询当前用户是否存在未支付订单：
   - 如果已经有 `PAY_WAIT` 状态订单，则直接返回已有 `payUrl`。
   - 如果存在 `CREATE` 状态订单，则继续补建支付单。
3. 如果当前没有可复用订单，则先查询商品信息，再创建本地订单。
4. 当 `marketType = 1` 时，会调用 `ProductPort#lockMarketPayOrder` 发起营销锁单，底层对接拼团营销服务。
5. `OrderService#doPrepayOrder` 调用支付宝 SDK `AlipayClient#pageExecute` 生成支付表单字符串。
6. 支付表单写入 `PayOrderEntity.payUrl` 后，再通过仓储更新订单支付信息，并最终把 `payUrl` 作为 `Response.data` 返回给前端。

## 与拼团营销的关系

拼团场景下，支付服务不会只做本地订单创建，还会额外调用营销服务完成锁单。对应代码入口在：

- `s-pay-mall-ddd-infrastructure/src/main/java/cn/bugstack/infrastructure/adapter/port/ProductPort.java`

其大概行为是：

1. 组装 `LockMarketPayOrderRequestDTO`
2. 调用 `groupBuyMarketService.lockMarketPayOrder(...)`
3. 解析拼团返回的优惠结果
4. 将优惠金额映射为 `MarketPayDiscountEntity`
5. 在预支付环节按拼团优惠后的价格生成支付单

因此，对于前端来说，拼团下单时除了商品 ID，还需要正确传递：

- `marketType = 1`
- `activityId`
- `teamId`（参团时传，开团时可空）

## 前端调用注意事项

1. `marketType` 必须传合法值：
   - `0`：无营销
   - `1`：拼团营销
2. 拼团场景下建议传入有效的 `activityId`，该值应来自前序拼团试算接口结果。
3. `teamId` 为空表示首次开团；参与已有团时，应传后端识别的队伍 ID。
4. 接口返回成功，仅表示“支付单创建成功”，**不代表用户已经支付成功**。
5. 如果用户已有未支付订单，后端可能直接返回已有订单的 `payUrl`，这属于正常幂等/复用行为。
6. `data` 是支付宝表单字符串，前端不能把它当作常规 JSON 业务对象使用。

## 相关源码位置

- 接口入口：`s-pay-mall-ddd-trigger/src/main/java/cn/bugstack/trigger/http/AliPayController.java`
- 请求 DTO：`s-pay-mall-ddd-api/src/main/java/cn/bugstack/api/dto/CreatePayRequestDTO.java`
- 通用响应：`s-pay-mall-ddd-api/src/main/java/cn/bugstack/api/response/Response.java`
- 下单主流程：`s-pay-mall-ddd-domain/src/main/java/cn/bugstack/domain/order/service/AbstractOrderService.java`
- 支付宝预支付：`s-pay-mall-ddd-domain/src/main/java/cn/bugstack/domain/order/service/OrderService.java`
- 购物车入参实体：`s-pay-mall-ddd-domain/src/main/java/cn/bugstack/domain/order/model/entity/ShopCartEntity.java`
- 支付单实体：`s-pay-mall-ddd-domain/src/main/java/cn/bugstack/domain/order/model/entity/PayOrderEntity.java`
- 营销类型枚举：`s-pay-mall-ddd-domain/src/main/java/cn/bugstack/domain/order/model/valobj/MarketTypeVO.java`
- 拼团营销适配：`s-pay-mall-ddd-infrastructure/src/main/java/cn/bugstack/infrastructure/adapter/port/ProductPort.java`
