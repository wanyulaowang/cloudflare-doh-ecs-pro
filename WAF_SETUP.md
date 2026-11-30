# Cloudflare WAF 配置建议

这个 Worker 默认关闭 `.workers.dev`，生产环境建议绑定自定义域名后再启用 WAF。  
高熵路径可以降低被扫描到的概率，但不能当作唯一访问控制。

## 1. 绑定自定义域名

先把 Worker 绑定到自定义域名，例如：

```text
doh.example.com
```

在 Cloudflare 控制台中：

```text
Workers & Pages → cloudflare-doh-ecs-pro → Settings → Domains & Routes
```

添加你的自定义域名。  
没有自定义域名时，WAF 和 Access 的配置都会受到限制。

## 2. 给 DoH / JSON 路径做限流

进入：

```text
Security → WAF → Rate limiting rules
```

新建一条规则，匹配你的两个真实路径：

```text
/your-doh-path
/your-json-path
```

表达式示例：

```text
(http.host eq "doh.example.com" and http.request.uri.path in {"/your-doh-path" "/your-json-path"})
```

建议动作：

```text
Block
```

阈值可以先从较宽松的值开始，例如：

```text
300 requests / 10 seconds / per IP
```

然后根据你的设备数量和 DNS 突发情况调整。  
不要把阈值设得过低，DNS 查询在短时间内可能有突发。

## 3. 限制请求方法

DoH 只应允许：

```text
GET
POST
```

JSON API 只应允许：

```text
GET
```

### DoH 路径

进入：

```text
Security → WAF → Custom rules
```

表达式：

```text
(http.host eq "doh.example.com" and http.request.uri.path eq "/your-doh-path" and not http.request.method in {"GET" "POST"})
```

动作：

```text
Block
```

### JSON 路径

表达式：

```text
(http.host eq "doh.example.com" and http.request.uri.path eq "/your-json-path" and http.request.method ne "GET")
```

动作：

```text
Block
```

这样可以减少无效方法扫描。

## 4. 只给自己用时建议启用 Access

如果服务只给自己或少数人使用，**Cloudflare Access 比单纯 WAF 更合适**。

进入：

```text
Cloudflare Zero Trust → Access → Applications
```

分别添加两个 Self-hosted application：

1. Domain 填：

```text
doh.example.com
```

Path 填：

```text
/your-doh-path
```

2. 再添加另一个 application，Path 填：

```text
/your-json-path
```

Policy 可以只允许你的邮箱、GitHub 账号或指定 IP。

这样即使路径泄露，别人也不能直接调用你的 DoH 服务。

## 5. 不建议对 DoH 使用 Managed Challenge

DoH 客户端通常是程序，不一定能处理浏览器挑战。  
在 DoH / JSON 路径上建议使用：

```text
Rate limiting
Block
Access
```

而不是：

```text
Managed Challenge
```

Managed Challenge 更适合网页，不适合 DNS API。

## 6. 验证

配置完成后，用下面方式验证。

### 首页

```bash
curl -I https://doh.example.com/
```

应返回 `200`。

### DoH GET

```bash
curl 'https://doh.example.com/your-doh-path?dns=BASE64URL_DNS_MESSAGE'
```

### DoH POST

```bash
curl \
  -H 'content-type: application/dns-message' \
  --data-binary @query.bin \
  'https://doh.example.com/your-doh-path'
```

### JSON GET

```bash
curl 'https://doh.example.com/your-json-path?name=example.com&type=A'
```

## 7. 总结

推荐顺序：

1. 绑定自定义域名
2. 对 DoH / JSON 精确路径做 Rate Limit
3. DoH 路径只允许 `GET / POST`
4. JSON 路径只允许 `GET`
5. 只给自己使用时，加 Cloudflare Access
6. 不要依赖高熵路径作为唯一防护
