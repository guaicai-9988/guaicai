# 商户开放接口契约 v1

适用于商户服务器调用平台的代收下单、代收查单、余额查询。确定日期 2026-12-22。

本文是对外契约：请求头、待签字符串、字段类型、错误码、状态值发布后不得悄悄改变。新增返回字段属于兼容变更，商户解析时应忽略不认识的字段。

代付接口、代收回调通知、收银台页面还没有实现，不在本版本内。

## 1. 对接前准备

平台后台需要先为商户配置：

1. API 网关地址，形如 `https://xxx.平台网关域名`。没有配置时全部接口拒绝。
2. API 白名单：商户服务器的出口公网 IP，逐个填写。白名单为空时全部接口拒绝。
3. 接口凭证：商户KEY（`appid`）和商户秘钥。秘钥只在生成时显示一次；重置后旧凭证立即失效。
4. 代收开关、代收方式，以及要使用的链的费率与单笔限额。

## 2. 请求约定

- 方法固定为 `POST`，不支持查询参数。
- 请求体为 UTF-8 编码的 JSON 对象，不超过 16 KB。没有参数时可以发送空请求体或 `{}`。
- 出现未声明的字段会被拒绝（`INVALID_PARAM`），避免可选字段拼错而没有发现。
- 金额一律是十进制**字符串**。请求中写 JSON 数字会被拒绝。返回的金额去掉小数末尾的 0，例如 `"100"`、`"100.5"`、`"100.001"`。商户端不要用浮点数处理金额。
- 时间一律是 UTC 毫秒时间戳（JSON 整数）。
- 订单号、会员标识区分大小写。

每个请求必须带以下请求头：

| 请求头 | 格式 | 说明 |
|---|---|---|
| `X-Appid` | 小写字母和数字 | 商户KEY |
| `X-Timestamp` | 13 位整数 | 当前 UTC 毫秒时间戳，与平台时间相差不能超过 300 秒 |
| `X-Nonce` | 16～64 位，只含 `A-Z a-z 0-9 _ -` | 随机数，每次请求都必须重新生成，重试也一样 |
| `X-Signature` | 64 位小写十六进制 | 签名，见第 3 节 |
| `Content-Type` | `application/json` | |

## 3. 签名

### 3.1 待签字符串

六行，用换行符 `\n`（字节 `0x0A`）连接，**末尾没有换行**：

```text
GCPAY-HMAC-SHA256
<请求方法，大写>
<请求路径>
<X-Timestamp 的值>
<X-Nonce 的值>
<请求体原始字节的 SHA-256，小写十六进制>
```

- 请求路径从 `/` 开始，不含协议、主机和查询参数，例如 `/open/payin/order/create`。
- 对**实际发送的请求体字节**计算 SHA-256。先把 JSON 序列化成字符串，用这个字符串计算签名并原样发送，不要序列化两次。
- 空请求体的 SHA-256 为 `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`。

### 3.2 签名值

```text
X-Signature = 小写十六进制( HMAC-SHA256( 密钥 = 商户秘钥字符串的 UTF-8 字节, 内容 = 待签字符串的 UTF-8 字节 ) )
```

商户秘钥是一段文本，直接当作字符串使用，**不要**先做 base64 解码。

### 3.3 标准样本

样本秘钥只用于核对算法，不是真实凭证。

样本一：

```text
商户秘钥   SAMPLE_ONLY_do_not_use_0123456789abcdefghij
路径       /open/payin/order/create
时间戳     1798000000000
随机数     b6f3c1d2e4a5968778695a4b3c2d1e0f
```

请求体（一行，159 字节，末尾没有换行）：

```json
{"merchantOrderNo":"T20261222-0001","chain":"TRON","amount":"100.5","memberId":"user-1001","notifyUrl":"https://merchant.example.com/notify","attach":"测试"}
```

待签字符串：

```text
GCPAY-HMAC-SHA256
POST
/open/payin/order/create
1798000000000
b6f3c1d2e4a5968778695a4b3c2d1e0f
04c43e914891000b11c2097da5b3b7ecb3f8d134d2e187799f8b419bffd2f903
```

签名：

```text
45727ccee64a0c5b9d94afd08f3176afeff559d6e7feac986260b68296a82172
```

样本二（空请求体）：路径 `/open/merchant/balance/query`，时间戳 `1798000000000`，随机数 `0123456789ABCDEF_-ab`，秘钥同上。签名：

```text
83655ff5238ab8b3ba334816f83a0b40d704dfb4668e2b6b0fdbf0c7c004d2e2
```

### 3.4 示例代码

Node.js：

```js
const crypto = require('crypto');

function sign(secret, path, timestamp, nonce, body) {
  const hash = crypto.createHash('sha256').update(body, 'utf8').digest('hex');
  const text = ['GCPAY-HMAC-SHA256', 'POST', path, timestamp, nonce, hash].join('\n');
  return crypto.createHmac('sha256', secret).update(text, 'utf8').digest('hex');
}

async function call(gateway, appid, secret, path, params) {
  const body = JSON.stringify(params);
  const timestamp = String(Date.now());
  const nonce = crypto.randomBytes(16).toString('hex');
  const res = await fetch(gateway + path, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-Appid': appid,
      'X-Timestamp': timestamp,
      'X-Nonce': nonce,
      'X-Signature': sign(secret, path, timestamp, nonce, body),
    },
    body,
  });
  return { status: res.status, ...(await res.json()) };
}
```

PHP：

```php
function gcpay_sign($secret, $path, $timestamp, $nonce, $body) {
    $text = implode("\n", ['GCPAY-HMAC-SHA256', 'POST', $path, $timestamp, $nonce, hash('sha256', $body)]);
    return hash_hmac('sha256', $text, $secret);
}

function gcpay_call($gateway, $appid, $secret, $path, array $params) {
    $body = json_encode((object) $params, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
    $timestamp = sprintf('%.0f', microtime(true) * 1000);
    $nonce = bin2hex(random_bytes(16));
    $ch = curl_init($gateway . $path);
    curl_setopt_array($ch, [
        CURLOPT_POST => true,
        CURLOPT_POSTFIELDS => $body,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => 15,
        CURLOPT_HTTPHEADER => [
            'Content-Type: application/json',
            'X-Appid: ' . $appid,
            'X-Timestamp: ' . $timestamp,
            'X-Nonce: ' . $nonce,
            'X-Signature: ' . gcpay_sign($secret, $path, $timestamp, $nonce, $body),
        ],
    ]);
    $response = curl_exec($ch);
    $status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);
    return [$status, $response === false ? null : json_decode($response, true)];
}
```

Java（JDK 8 及以上，仅用标准库）：

```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.io.ByteArrayOutputStream;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.SecureRandom;
import java.util.LinkedHashMap;
import java.util.Map;

public class GcpayClient {
    public static String sign(String secret, String path, String timestamp, String nonce, String body)
            throws Exception {
        MessageDigest sha256 = MessageDigest.getInstance("SHA-256");
        String hash = hex(sha256.digest(body.getBytes(StandardCharsets.UTF_8)));
        String text = "GCPAY-HMAC-SHA256\nPOST\n" + path + "\n" + timestamp + "\n" + nonce + "\n" + hash;
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
        return hex(mac.doFinal(text.getBytes(StandardCharsets.UTF_8)));
    }

    public static String[] call(String gateway, String appid, String secret, String path, Map<String, String> params)
            throws Exception {
        String body = toJson(params);
        String timestamp = String.valueOf(System.currentTimeMillis());
        String nonce = randomNonce();
        HttpURLConnection conn = (HttpURLConnection) new URL(gateway + path).openConnection();
        conn.setRequestMethod("POST");
        conn.setConnectTimeout(15000);
        conn.setReadTimeout(15000);
        conn.setDoOutput(true);
        conn.setRequestProperty("Content-Type", "application/json");
        conn.setRequestProperty("X-Appid", appid);
        conn.setRequestProperty("X-Timestamp", timestamp);
        conn.setRequestProperty("X-Nonce", nonce);
        conn.setRequestProperty("X-Signature", sign(secret, path, timestamp, nonce, body));
        OutputStream out = conn.getOutputStream();
        out.write(body.getBytes(StandardCharsets.UTF_8));
        out.close();
        int status = conn.getResponseCode();
        InputStream in = status >= 400 ? conn.getErrorStream() : conn.getInputStream();
        String response = in == null ? "" : readFully(in);
        conn.disconnect();
        return new String[] { String.valueOf(status), response };
    }

    static String toJson(Map<String, String> params) {
        if (params == null || params.isEmpty()) {
            return "{}";
        }
        StringBuilder sb = new StringBuilder();
        sb.append('{');
        boolean first = true;
        for (Map.Entry<String, String> e : params.entrySet()) {
            if (!first) {
                sb.append(',');
            }
            first = false;
            sb.append('"').append(escapeJson(e.getKey())).append("\":\"")
                    .append(escapeJson(e.getValue())).append('"');
        }
        sb.append('}');
        return sb.toString();
    }

    static String escapeJson(String s) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            switch (c) {
                case '"':
                    sb.append("\\\"");
                    break;
                case '\\':
                    sb.append("\\\\");
                    break;
                case '\b':
                    sb.append("\\b");
                    break;
                case '\f':
                    sb.append("\\f");
                    break;
                case '\n':
                    sb.append("\\n");
                    break;
                case '\r':
                    sb.append("\\r");
                    break;
                case '\t':
                    sb.append("\\t");
                    break;
                default:
                    if (c < 0x20) {
                        sb.append(String.format("\\u%04x", (int) c));
                    } else {
                        sb.append(c);
                    }
            }
        }
        return sb.toString();
    }

    static String randomNonce() {
        byte[] buf = new byte[16];
        new SecureRandom().nextBytes(buf);
        return hex(buf);
    }

    static String hex(byte[] bytes) {
        StringBuilder sb = new StringBuilder(bytes.length * 2);
        for (byte b : bytes) {
            sb.append(String.format("%02x", b & 0xff));
        }
        return sb.toString();
    }

    static String readFully(InputStream in) throws Exception {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        byte[] buf = new byte[4096];
        int n;
        while ((n = in.read(buf)) >= 0) {
            out.write(buf, 0, n);
        }
        in.close();
        return new String(out.toByteArray(), StandardCharsets.UTF_8);
    }
}
```

调用时用 `LinkedHashMap` 放入参数，金额写成字符串，例如 `params.put("amount", "100.5")`。若改用 Jackson、Gson、Fastjson，先序列化成字符串，再用**同一字符串**计算签名并原样发送。

## 4. 响应约定

```json
{ "code": "SUCCESS", "message": "成功", "data": { } }
```

- 成功时 HTTP 状态码为 200 且 `code` 为 `SUCCESS`。两个条件都要判断。
- 失败时 HTTP 状态码为 4xx 或 5xx，`code` 为错误码，`data` 为 `null`。
- 程序只按 `code` 判断，`message` 只供人工排查，文字可能调整。

## 5. 错误码

| HTTP | `code` | 含义 | 处理 |
|---|---|---|---|
| 400 | `INVALID_REQUEST` | 请求头缺失或格式错误、带了查询参数、请求体不是 JSON 对象 | 修正后重发 |
| 400 | `INVALID_PARAM` | 业务参数不正确 | 按 `message` 修正 |
| 400 | `AMOUNT_OUT_OF_RANGE` | 金额不在单笔限额内 | 调整金额 |
| 400 | `FEE_NOT_LESS_THAN_AMOUNT` | 手续费不小于订单金额 | 调整金额 |
| 401 | `AUTH_INVALID` | 商户KEY 不存在、已作废或签名错误（不区分） | 核对凭证与签名 |
| 401 | `TIMESTAMP_EXPIRED` | 时间戳超出范围 | 校准服务器时间 |
| 401 | `NONCE_REPLAYED` | 随机数已使用 | 换新的随机数重新签名 |
| 403 | `GATEWAY_MISMATCH` | 没有使用分配给该商户的网关地址 | 核对网关地址 |
| 403 | `IP_NOT_ALLOWED` | 来源 IP 不在 API 白名单 | 把 `message` 中的 IP 提交平台 |
| 403 | `MERCHANT_UNAVAILABLE` | 商户已禁用 | 联系平台 |
| 403 | `PAYIN_DISABLED` | 商户未开通代收 | 联系平台 |
| 403 | `CHAIN_UNAVAILABLE` | 该链未开通代收 | 换链或联系平台 |
| 403 | `ADDRESS_UNAVAILABLE` | 没有可用的收款地址，或该会员的地址已停用 | 联系平台 |
| 404 | `ORDER_NOT_FOUND` | 该商户下没有此订单 | |
| 409 | `DUPLICATE_CONFLICT` | 商户订单号已存在，且参数不同 | 不要重试；核对订单或换新订单号 |
| 409 | `AMOUNT_SLOTS_FULL` | 该金额附近的待付订单已满 | 稍后重试或调整金额 |
| 413 | `BODY_TOO_LARGE` | 请求体超过 16 KB | |
| 429 | `RATE_LIMITED` | 请求过于频繁 | 等待一分钟后重试 |
| 500 | `INTERNAL_ERROR` | 系统异常，**结果未知** | 用原商户订单号重试或查单 |

下单请求的结果判断：

- 收到 4xx：本次请求没有创建订单。
- 收到 5xx、超时或连接中断：结果未知。用**原商户订单号和原参数**重新下单（每次换新的时间戳和随机数），或先查单。不要换新订单号，否则可能产生两张订单。

限频：每个商户每分钟 600 次，每个来源 IP 每分钟 1200 次。

## 6. 代收下单

`POST /open/payin/order/create`

| 字段 | 必填 | 类型 | 说明 |
|---|---|---|---|
| `merchantOrderNo` | 是 | string | 商户订单号，1～64 位 ASCII 可见字符，不含空格，同一商户内唯一 |
| `chain` | 是 | string | `TRON`（USDT-TRC20）、`ETH`（USDT-ERC20）、`BSC`（USDT-BEP20） |
| `amount` | 是 | string | USDT 金额，大于 0，最多 2 位小数，如 `"100.5"` |
| `memberId` | 视情况 | string | 付款会员标识，1～64 位 ASCII 可见字符。代收方式为平台地址时必填，同一会员在同一条链上使用固定地址 |
| `notifyUrl` | 是 | string | 异步通知地址，只允许 `https`，不能指向内网，最长 512 |
| `returnUrl` | 否 | string | 付款完成后的跳转地址，`http` 或 `https`，最长 512 |
| `attach` | 否 | string | 附加数据，最多 255 个字符，不能含控制字符，原样返回 |

返回 `data` 为第 8 节的订单对象，另加：

| 字段 | 类型 | 说明 |
|---|---|---|
| `duplicate` | boolean | `true` 表示商户订单号已存在且参数相同，返回的是原订单，没有新建 |

**必须让付款人按 `payableAmount` 付款，不能用请求时的 `amount`。** 代收方式为商户自有地址时，平台用金额区分订单，`payableAmount` 可能与 `amount` 相差最多 0.050，有 3 位小数；金额不完全一致的转账不会自动匹配。

重复下单时参与比较的参数为 `chain`、`amount`、`memberId`、`notifyUrl`。只有 `returnUrl`、`attach` 不同仍按重复请求处理，返回原订单的值。

原订单已超时或已支付时，重复请求也返回原订单，不会重新生成。需要重新付款时使用新的商户订单号。

## 7. 代收查单

`POST /open/payin/order/query`

`orderNo`（平台订单号）与 `merchantOrderNo`（商户订单号）必须且只能传一个。返回 `data` 为订单对象。只能查到本商户的订单。

## 8. 订单对象

| 字段 | 类型 | 说明 |
|---|---|---|
| `orderNo` | string | 平台订单号 |
| `merchantOrderNo` | string | 商户订单号 |
| `status` | string | 见下表 |
| `chain` | string | 链 |
| `currency` | string | `USDT` |
| `requestAmount` | string | 下单请求金额 |
| `payableAmount` | string | 应付金额 |
| `address` | string | 收款地址 |
| `memberId` | string / null | 会员标识 |
| `attach` | string / null | 附加数据 |
| `actualAmount` | string / null | 实收金额，支付成功后有值，可能与应付金额不同 |
| `feeAmount` | string / null | 手续费，支付成功后有值 |
| `txid` | string / null | 交易哈希，支付成功后有值 |
| `createTime` | integer | 下单时间 |
| `expireTime` | integer | 付款截止时间 |
| `paidTime` | integer / null | 入账时间 |
| `cashierUrl` | string | 收银台链接。**只有平台为商户开启后才返回，默认没有这个字段** |

| `status` | 含义 |
|---|---|
| `PENDING` | 待支付。过了 `expireTime` 仍可能短暂为此状态：截止前的转账要等区块最终确认后才入账 |
| `PAID` | 已支付，不会再变化 |
| `EXPIRED` | 已超时。平台人工核实迟到的转账后，可能变为 `PAID` |
| `CANCELLED` | 已取消 |

商户以 `PAID` 和 `actualAmount` 作为发货依据，不能只看 `payableAmount`。

## 9. 余额查询

`POST /open/merchant/balance/query`，没有参数。

| 字段 | 类型 | 说明 |
|---|---|---|
| `currency` | string | `USDT`，不区分链 |
| `available` | string | 可用余额。代收方式为商户自有地址时只扣手续费，可能为负数，如 `"-1.5"` |
| `frozen` | string | 冻结余额 |

## 10. 与旧系统的差异

| 旧行为 | 新行为 | 对商户的影响 |
|---|---|---|
| MD5 拼接秘钥签名 | HMAC-SHA256 签原始请求体，带时间戳和随机数 | 重写签名代码 |
| 白名单为空不限制 | 为空即拒绝 | 对接前提交服务器出口 IP |
| 任意域名可访问 | 只能用分配的网关地址 | 修改接口地址 |
| 商户订单号全平台唯一 | 同一商户内唯一 | 无需再避让其他商户 |
| 重复订单号一律报错 | 同参数返回原订单，异参数返回 409 | 超时后可以安全重试 |
| 金额为数字 | 金额为字符串 | 调整解析代码 |
| 接收商品名称、描述、数量 | 只保留 `attach` | 不要再传，否则按未知字段拒绝 |
