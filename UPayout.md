# 商户代付开放接口契约 v1

适用于商户服务器调用平台的代付下单、代付查单、余额查询，以及平台向商户发送的代付回调和代付反查。确定日期 2026-12-24。

本文是对外契约：请求头、待签字符串、字段类型、错误码、状态值发布后不得悄悄改变。新增返回字段属于兼容变更，商户解析时应忽略不认识的字段。

代付目前只实现了 TRON 测试网，`ETH`、`BSC` 下单返回 `CHAIN_UNAVAILABLE`。

## 1. 对接前准备

平台后台需要先为商户配置：

1. API 网关地址，形如 `https://xxx.平台网关域名`。没有配置时全部接口拒绝。
2. API 白名单：商户服务器的出口公网 IP，逐个填写。白名单为空时全部接口拒绝。
3. 接口凭证：商户KEY（`appid`）和商户秘钥。秘钥只在生成时显示一次；重置后旧凭证立即失效。
4. 代付开关、该链的代付手续费与单笔限额，以及按需开启的反查、延迟出款和确认规则。

## 2. 请求约定

- 方法固定为 `POST`，不支持查询参数。
- 请求体为 UTF-8 编码的 JSON 对象，不超过 16 KB。没有参数时可以发送空请求体或 `{}`。
- 出现未声明的字段会被拒绝（`INVALID_PARAM`），避免可选字段拼错而没有发现。
- 金额一律是十进制**字符串**。请求中写 JSON 数字会被拒绝。返回的金额去掉小数末尾的 0，例如 `"100"`、`"100.5"`、`"100.001"`。商户端不要用浮点数处理金额。
- 时间一律是 UTC 毫秒时间戳（JSON 整数）。
- 订单号区分大小写。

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

- 请求路径从 `/` 开始，不含协议、主机和查询参数，例如 `/open/payout/order/create`。
- 对**实际发送的请求体字节**计算 SHA-256。先把 JSON 序列化成字符串，用这个字符串计算签名并原样发送，不要序列化两次。
- 空请求体的 SHA-256 为 `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`。

### 3.2 签名值

```text
X-Signature = 小写十六进制( HMAC-SHA256( 密钥 = 商户秘钥字符串的 UTF-8 字节, 内容 = 待签字符串的 UTF-8 字节 ) )
```

商户秘钥是一段文本，直接当作字符串使用，**不要**先做 base64 解码。

### 3.3 标准样本

样本秘钥只用于核对算法，不是真实凭证。样本一使用代收下单路径，只核对签名算法，代付下单时把路径换成实际请求路径。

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
| 400 | `ADDRESS_NOT_ALLOWED` | 代付收款地址是平台地址、代收地址或合约地址 | 更换收款地址 |
| 401 | `AUTH_INVALID` | 商户KEY 不存在、已作废或签名错误（不区分） | 核对凭证与签名 |
| 401 | `TIMESTAMP_EXPIRED` | 时间戳超出范围 | 校准服务器时间 |
| 401 | `NONCE_REPLAYED` | 随机数已使用 | 换新的随机数重新签名 |
| 403 | `GATEWAY_MISMATCH` | 没有使用分配给该商户的网关地址 | 核对网关地址 |
| 403 | `IP_NOT_ALLOWED` | 来源 IP 不在 API 白名单 | 把 `message` 中的 IP 提交平台 |
| 403 | `MERCHANT_UNAVAILABLE` | 商户已禁用 | 联系平台 |
| 403 | `PAYOUT_DISABLED` | 商户未开通代付 | 联系平台 |
| 403 | `CHAIN_UNAVAILABLE` | 该链未开通代付 | 换链或联系平台 |
| 404 | `ORDER_NOT_FOUND` | 该商户下没有此订单 | |
| 409 | `DUPLICATE_CONFLICT` | 商户订单号已存在，且参数不同 | 不要重试；核对订单或换新订单号 |
| 409 | `INSUFFICIENT_BALANCE` | 可用余额不足以支付代付金额与手续费 | 补足余额后重试 |
| 409 | `RECHECK_FAILED` | 代付反查没有得到商户明确认可 | 检查反查接口后用原订单号重试 |
| 413 | `BODY_TOO_LARGE` | 请求体超过 16 KB | |
| 429 | `RATE_LIMITED` | 请求过于频繁 | 等待一分钟后重试 |
| 500 | `INTERNAL_ERROR` | 系统异常，**结果未知** | 用原商户订单号重试或查单 |

下单请求的结果判断：

- 收到 4xx：本次请求没有创建订单。
- 收到 5xx、超时或连接中断：结果未知。用**原商户订单号和原参数**重新下单（每次换新的时间戳和随机数），或先查单。不要换新订单号，否则可能产生两张订单，造成重复付款。

限频：每个商户每分钟 600 次，每个来源 IP 每分钟 1200 次。

## 6. 代付下单

`POST /open/payout/order/create`

| 字段 | 必填 | 类型 | 说明 |
|---|---|---|---|
| `merchantOrderNo` | 是 | string | 商户订单号，1～64 位 ASCII 可见字符，不含空格，同一商户的代付订单内唯一 |
| `chain` | 是 | string | `TRON`、`ETH`、`BSC` |
| `address` | 是 | string | 收款地址。ETH、BSC 地址必须是 EIP-55 校验和写法 |
| `amount` | 是 | string | 收款人应收到的 USDT 数额，大于 0，最多 2 位小数 |
| `notifyUrl` | 是 | string | 异步通知地址，只允许 `https`，不能指向内网，最长 512 |
| `attach` | 否 | string | 附加数据，最多 255 个字符，不能含控制字符，原样返回 |

返回 `data` 为第 8 节的订单对象，另加 `duplicate`：`true` 表示商户订单号已存在且参数相同，返回的是原订单，没有新建。

- 手续费在 `amount` 之外另收。下单成功时从可用余额冻结 `amount + feeAmount`；余额不足返回 `INSUFFICIENT_BALANCE`，不创建订单。
- 重复下单时参与比较的参数为 `chain`、`address`、`amount`、`notifyUrl`。参数相同返回原订单，不同返回 `DUPLICATE_CONFLICT`。原订单已失败时也返回原订单，需要重新付款时使用新的商户订单号。
- 下单成功只表示已受理。订单可能还要等商户在 Telegram 群内确认，或等延迟出款时间。
- **超时或 5xx 时必须用原商户订单号重试或查单。换新订单号可能造成重复付款。**

## 7. 代付查单

`POST /open/payout/order/query`

`orderNo` 与 `merchantOrderNo` 必须且只能传一个。只能查到本商户的代付订单。

## 8. 代付订单对象

| 字段 | 类型 | 说明 |
|---|---|---|
| `orderNo` | string | 平台订单号，`PO` 开头 |
| `merchantOrderNo` | string | 商户订单号 |
| `status` | string | 见下表 |
| `chain` | string | 链 |
| `currency` | string | `USDT` |
| `address` | string | 收款地址 |
| `amount` | string | 代付金额 |
| `feeAmount` | string | 手续费 |
| `attach` | string / null | 附加数据 |
| `txid` | string / null | 交易哈希。有值不代表成功，以 `status` 为准；`PROCESSING` 期间可能变化或变回 null |
| `failCode` | string / null | 失败原因代码，只在 `FAILED` 时有值 |
| `createTime` | integer | 下单时间 |
| `finishTime` | integer / null | 成功或失败的时间 |

| `status` | 含义 |
|---|---|
| `PROCESSING` | 处理中，资金保持冻结。**不能当作失败，也不能换订单号重新付款** |
| `SUCCESS` | 已付款成功，不会再变化 |
| `FAILED` | 已失败，不会再变化。本金与手续费已全额退回可用余额 |

| `failCode` | 含义 |
|---|---|
| `REJECTED` | 被商户的确认人或平台拒绝，没有出款 |
| `TRANSFER_FAILED` | 链上没有付款成功，平台核对后已退回 |

以后可能增加新的 `failCode`。程序按 `status` 判断结果，不认识的 `failCode` 按失败处理。

## 9. 余额查询

`POST /open/merchant/balance/query`，没有参数。

| 字段 | 类型 | 说明 |
|---|---|---|
| `currency` | string | `USDT`，不区分链 |
| `available` | string | 可用余额。代收方式为商户自有地址时只扣手续费，可能为负数，如 `"-1.5"` |
| `frozen` | string | 冻结余额 |

## 10. 代付反查

平台为商户开启反查并填写反查地址后，每次代付下单时，平台先向该地址发送一次 `POST`，由商户核对这笔代付确实由自己发起。

- 签名协议、请求头与第 11 节的回调相同，商户必须验签。
- 平台只等 5 秒，不跟随重定向，不自动重试。
- 下单请求会等反查结束才返回，因此商户调用下单接口的超时应大于 10 秒，且反查接口不能依赖下单接口先返回。

请求体：

```json
{"event":"payout.recheck","data":{"merchantOrderNo":"W20261224-0001","chain":"TRON","currency":"USDT","address":"TBXSw8fM4jpQkGc6zZjsVABFpVN7UvXPdV","amount":"100.5"}}
```

商户应核对商户订单号、链、收款地址、金额与自己的记录完全一致。认可时返回 HTTP **200**，响应体为 JSON：

```json
{"code":"SUCCESS"}
```

其他任何结果（其他 `code`、其他状态码、超时、不是 JSON、响应超过 4 KB）都视为不通过：下单返回 `RECHECK_FAILED`，不创建订单，不冻结资金。商户可以用原订单号重试。

### 10.1 反查标准样本

样本秘钥与第 3.3 节相同。路径 `/payout/recheck`，时间戳 `1798000000000`，随机数 `c0d1e2f30415263748596a7b8c9daebf`，请求体为上面那一行（167 字节，末尾没有换行）。

```text
请求体 SHA-256   a8ca696a86a1752e35573140f3c88f2a8636602db9c95eff73980365ba281162
签名             ce3f85ade45b9314fc346362b00fb3ffac87a459a4b3c0b70ea87dd07e885b61
```

## 11. 代付回调通知

订单变为成功或失败时，平台向该订单的 `notifyUrl` 发送 `POST`。签名协议与第 3 节相同，每次发送使用新的时间戳和随机数。

请求头与第 2 节相同：`X-Appid`、`X-Timestamp`、`X-Nonce`、`X-Signature`、`Content-Type: application/json`。

待签字符串中的路径是 `notifyUrl` 的路径部分，从 `/` 开始，不含协议、主机和查询参数。例如 `https://merchant.example.com/pay/notify?x=1` 的路径是 `/pay/notify`。

请求体是 UTF-8 JSON，生成后重发也不改。`data` 为第 8 节的订单对象。

| `event` | 时机 |
|---|---|
| `payout.success` | 已付款成功：转账所在区块已固化，之后不会改变 |
| `payout.failed` | 订单失败，资金已退回。原因见 `failCode` |

每个订单只会产生其中一种。链上执行失败或交易过期时，平台需要先人工核对，期间订单仍为 `PROCESSING`，不发通知。

商户确认收到的条件：HTTP 状态码为 **200**，且响应内容去掉首尾空白后等于 `OK` 或 `SUCCESS`，不区分大小写。其他状态码、超时、连接失败、内容不符都视为未收到。

自动发送最多 5 次：第 1 次在结果确定后立即发送，失败后分别间隔 20 秒、30 秒、60 秒、300 秒再发；第 5 次仍未确认则停止。之后平台可以手动重发同一报文。发送途中故障时，商户可能收到重复通知，必须按 `orderNo` 或 `merchantOrderNo` 做幂等，已处理过的订单再次收到时仍返回确认。

平台请求超时 10 秒，不跟随重定向。`notifyUrl` 必须是 https，且不能解析到内网地址。

验签时必须用收到的**原始请求体字节**，不要先解析再重新序列化。时间戳与本机相差超过 300 秒应拒绝。随机数在时间窗口内重复出现应拒绝。

## 12. 与旧系统的差异

| 旧行为 | 新行为 | 对商户的影响 |
|---|---|---|
| MD5 拼接秘钥签名 | HMAC-SHA256 签原始请求体，带时间戳和随机数 | 重写签名代码 |
| 白名单为空不限制 | 为空即拒绝 | 对接前提交服务器出口 IP |
| 任意域名可访问 | 只能用分配的网关地址 | 修改接口地址 |
| 商户订单号全平台唯一 | 同一商户内唯一 | 无需再避让其他商户 |
| 重复订单号一律报错 | 同参数返回原订单，异参数返回 409 | 超时后可以安全重试 |
| 金额为数字 | 金额为字符串 | 调整解析代码 |
| 字段 `df_sn`、`money`、`receive_address`、`chain_type`、`notify_url` | `merchantOrderNo`、`amount`、`address`、`chain`、`notifyUrl` | 按第 6 节调整字段 |
| 金额超过 2 位小数时直接截断 | 拒绝 | 下单前自行处理小数位 |
| 反查请求没有签名，响应 `code` 为 200 即通过 | 反查请求带签名，响应 `code` 必须为 `"SUCCESS"` | 按第 10 节重写反查接口 |
| 没有配置手续费时用系统默认值 | 没有配置就拒绝下单 | 开通前由平台配置 |
| 回调 MD5 签名，响应为 `OK` 即成功 | HMAC-SHA256，HTTP 200 且响应为 `OK` 或 `SUCCESS` | 重写回调验签；按订单号去重 |
