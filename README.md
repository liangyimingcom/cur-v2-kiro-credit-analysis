# CUR V2 Kiro Credit Analysis

使用 AWS CUR V2（HourlyCUR）和 Athena 查询 **Kiro / Amazon Q Developer** 用户 Credit 使用情况，含 EDP 折扣分析，提供完整 SQL 查询方案和用户映射关联方法。

## 文档说明

| 文件 | 说明 |
|------|------|
| `CUR-V2-Kiro-Credit-Analysis-Sample.md` | 完整分析指南，含 Sample 示例数据演示 |

## 适用场景

- 企业批量订阅 Kiro / Q Developer，需要按用户统计费用
- 分析 Credit 超额用户及超额费用
- 结合 EDP 折扣计算实际净费用
- 跨产品（Kiro + Q Developer）费用汇总

## 前置条件

1. 已配置 **AWS CUR V2（BCM Data Exports，HourlyCUR，CSV 格式，HOURLY 粒度）**
2. 已在 Athena 创建 `cur_db.hourly_cur` 表（Partition Projection）
3. 已导出 Identity Center 用户列表并创建 `cur_db.identity_center_users` 映射表

## 快速开始

参考 `CUR-V2-Kiro-Credit-Analysis-Sample.md` 中的步骤：

1. **第三节** — Athena 查询 Kiro 使用量（基础查询 + Credit 超额）
2. **第四节** — 建立 Identity Center 用户名映射
3. **第五节** — 关联用户名输出完整费用报告
4. **第六节** — Q Developer 查询
5. **【核心章节】第七节** — Kiro + Q Developer 合并查询（7 个完整 SQL）

## CUR V2 适配要点

```sql
-- 数值列需 CAST
CAST(line_item_blended_cost AS double)

-- 排除 Tax 行
AND line_item_line_item_type != 'Tax'

-- 分区过滤
WHERE billing_period = 'YYYY-MM'

-- 时间戳解析
from_iso8601_timestamp(line_item_usage_start_date)
```

## 参考链接

- [Kiro 定价](https://kiro.dev/pricing/)
- [AWS CUR V2 文档](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html)
- [Amazon Q Developer 定价](https://aws.amazon.com/q/developer/pricing/)
# 使用 CUR V2 账单分析 Kiro 和 Q Developer 用户的 Credit 用量

## 通过 AWS CUR V2（HourlyCUR, CSV 格式）和 Athena 查询 Kiro/Q Developer 用户 Credit 使用情况，含 EDP 折扣分析，提供完整 SQL 查询方案和用户映射关联方法。

> Export type: **CUR V2 (HourlyCUR)** — BCM Data Exports
> 表名: `cur_db.hourly_cur`
> 分区键: `billing_period`（Hive 格式 `BILLING_PERIOD=YYYY-MM`）
> 数据区域: S3 和 Athena 均在 `ap-northeast-2`
> 账户: `<your-account-id>`

---

## 一、背景

### 1、Kiro 和 Q Developer 的计费模式

Kiro 和 Amazon Q Developer 都是基于 **Credit（积分）** 的订阅制服务，通过 AWS IAM Identity Center 管理用户身份。两者在 CUR 账单中的数据结构非常相似。

#### Kiro 订阅级别

| Plan | 月费 | 内含 Credit | 超额单价 |
|------|------|------------|---------|
| Pro | $20/月 | 1,000 Credits | $0.04/credit |
| Pro+ | $40/月 | 2,000 Credits | $0.04/credit |
| Power | $200/月 | 10,000 Credits | $0.04/credit |

#### CUR 中的计费数据结构

在 CUR 账单中，Kiro 的每个用户每月会产生三类记录：

```mermaid
flowchart TB
    subgraph CUR["CUR V2 账单中的 Kiro 数据"]
        direction TB
        A["monthly-subscription 记录"] --> A1["每小时一条（HOURLY 粒度）"]
        A --> A2["usage_amount = 0.0"]
        A --> A3["blended_cost = 月费 ÷ 当月小时数"]

        B["Credits 记录"] --> B1["仅在用户实际使用时产生"]
        B --> B2["usage_amount = 实际消耗的 Credit 数"]
        B --> B3["blended_cost = 0.0（未超额时）"]
        B --> B4["blended_cost > 0（超额时，按 $0.04/credit）"]

        C["EdpDiscount 记录"] --> C1["EDP 企业折扣"]
        C --> C2["blended_cost = 0.0"]
        C --> C3["unblended_cost = 负值（折扣金额）"]
        C --> C4["无 resource_id（不关联用户）"]
    end
```

**关于 EDP 折扣行（EdpDiscount）：** 这是 Enterprise Discount Program 的折扣记录。`line_item_line_item_type = 'EdpDiscount'`，`blended_cost` 始终为 0，折扣金额体现在 `unblended_cost`（负值）。EDP 折扣行没有 `resource_id`，无法关联到具体用户，是账户级别的整体折扣。

**关于 Tax 行：** CUR V2 中包含 `line_item_line_item_type = 'Tax'` 的税务行，`blended_cost` 和 `unblended_cost` 均为 0，查询时需排除。

#### CUR V2 与 Legacy CUR 的关键差异

| 特性 | CUR V2 (本文) | Legacy CUR |
|------|--------------|-----------|
| 分区键 | `billing_period`（如 `2026-02`） | `year` + `month` |
| 数据格式 | CSV + GZIP（OpenCSVSerde，全 string 类型） | Parquet（原生类型） |
| 数值列 | 需要 `CAST(... AS double)` | 直接使用 |
| EDP 折扣行 | 有（`EdpDiscount` 类型） | 无 |
| Tax 行 | 有（需排除） | 无 |
| S3 路径 | `BILLING_PERIOD=YYYY-MM/` | `year=YYYY/month=M/` |

### 2、CUR V2 (HourlyCUR) 配置

| 配置项 | 值 |
|--------|-----|
| Export 名称 | `HourlyCUR` |
| Export 类型 | BCM Data Exports（新版） |
| 格式 | TEXT/CSV + GZIP 压缩 |
| 粒度 | HOURLY |
| 包含资源 ID | TRUE |
| 覆盖模式 | OVERWRITE_REPORT |
| S3 Bucket | `hcms-hourly-bill-<your-account-id>` (ap-northeast-2) |
| 数据范围 | 2025-11 至今 |

## 二、Athena 环境

### 已部署资源

| 资源 | 值 | 区域 |
|------|---|------|
| Database | `cur_db` | ap-northeast-2 |
| CUR 数据表 | `cur_db.hourly_cur`（Partition Projection） | ap-northeast-2 |
| 用户映射表 | `cur_db.identity_center_users`（N 用户） | ap-northeast-2 |
| 结果 Bucket | `ap-ne2-athena-result-<your-account-id>` | ap-northeast-2 |

> 详细部署过程见 `CUR-Athena-Deploy-Log.md`

## 三、使用 Athena 查询 CUR 数据获取 Kiro 使用量

> **CUR V2 适配要点：** 所有数值列需 `CAST(... AS double)`，排除 Tax 行 `line_item_line_item_type != 'Tax'`，分区用 `billing_period = 'YYYY-MM'`。

### 1、查询当月 Kiro 使用量并理解账单逻辑

```sql
SELECT identity_time_interval as time_range,
    line_item_line_item_type as item_type,
    line_item_operation as cost_type,
    ROUND(CAST(line_item_usage_amount AS double), 2) as usage_amount,
    product_usagetype as usage_type,
    line_item_line_item_description as description,
    line_item_resource_id as user_id,
    CAST(line_item_blended_cost AS double) as blended_cost,
    CAST(line_item_unblended_cost AS double) as unblended_cost
FROM cur_db.hourly_cur
WHERE billing_period = '2026-02'
    AND line_item_product_code = 'Kiro'
    AND line_item_line_item_type != 'Tax'
ORDER BY time_range, usage_type
LIMIT 50;
```

### 2、更多 Kiro 查询范例

#### 2.1 按用户汇总 Kiro 费用

```sql
SELECT
    line_item_resource_id as user_id,
    ROUND(SUM(CAST(line_item_blended_cost AS double)), 4) as total_blended_cost,
    ROUND(SUM(CAST(line_item_unblended_cost AS double)), 4) as total_unblended_cost
FROM cur_db.hourly_cur
WHERE billing_period = '2026-02'
    AND line_item_product_code = 'Kiro'
    AND line_item_line_item_type != 'Tax'
GROUP BY line_item_resource_id
ORDER BY total_unblended_cost DESC;
```

#### 2.2 仅查看 Credit 使用量（不含订阅费）

```sql
SELECT
    line_item_resource_id as user_id,
    ROUND(SUM(CAST(line_item_usage_amount AS double)), 2) as total_credits_used,
    ROUND(SUM(CAST(line_item_blended_cost AS double)), 4) as overage_cost
FROM cur_db.hourly_cur
WHERE billing_period = '2026-02'
    AND line_item_product_code = 'Kiro'
    AND line_item_operation = 'Credits'
    AND line_item_line_item_type = 'Usage'
GROUP BY line_item_resource_id
ORDER BY total_credits_used DESC;
```

#### 2.3 查看所有 Kiro Plan 类型和用户数

```sql
SELECT
    CASE
        WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
        WHEN product_usagetype LIKE '%Power%' THEN 'Power'
        WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
    END as plan_type,
    COUNT(DISTINCT line_item_resource_id) as user_count,
    ROUND(SUM(CAST(line_item_blended_cost AS double)), 2) as total_subscription_cost
FROM cur_db.hourly_cur
WHERE billing_period = '2026-02'
    AND line_item_product_code = 'Kiro'
    AND line_item_operation = 'monthly-subscription'
    AND line_item_line_item_type = 'Usage'
GROUP BY
    CASE
        WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
        WHEN product_usagetype LIKE '%Power%' THEN 'Power'
        WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
    END
ORDER BY total_subscription_cost DESC;
```

### 3、查询每个用户的 Kiro Credit 使用情况

```sql
WITH user_plans AS (
    SELECT DISTINCT
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        CASE
            WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
            WHEN product_usagetype LIKE '%Power%' THEN 'Power'
            WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
        END as subscription_plan
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_operation = 'monthly-subscription'
        AND line_item_line_item_type = 'Usage'
)
SELECT
    p.subscription_plan,
    CASE
        WHEN p.subscription_plan = 'Pro' THEN 1000
        WHEN p.subscription_plan = 'Pro+' THEN 2000
        WHEN p.subscription_plan = 'Power' THEN 10000
    END as plan_credits,
    p.user_id,
    ROUND(SUM(CAST(c.line_item_usage_amount AS double)), 2) as total_credits
FROM cur_db.hourly_cur c
JOIN user_plans p ON SPLIT_PART(c.line_item_resource_id, 'user/', 2) = p.user_id
WHERE c.billing_period = '2026-02'
    AND c.line_item_product_code = 'Kiro'
    AND c.line_item_operation = 'Credits'
    AND c.line_item_line_item_type = 'Usage'
GROUP BY p.subscription_plan, p.user_id
ORDER BY
    CASE WHEN p.subscription_plan = 'Pro' THEN 1 WHEN p.subscription_plan = 'Pro+' THEN 2 WHEN p.subscription_plan = 'Power' THEN 3 END,
    total_credits DESC;
```

### 4、查询超额用户（超过 Plan 内 Credit 额度）

```sql
WITH user_plans AS (
    SELECT DISTINCT
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        CASE
            WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
            WHEN product_usagetype LIKE '%Power%' THEN 'Power'
            WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
        END as subscription_plan
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_operation = 'monthly-subscription'
        AND line_item_line_item_type = 'Usage'
),
user_usage AS (
    SELECT
        p.subscription_plan,
        CASE
            WHEN p.subscription_plan = 'Pro' THEN 1000
            WHEN p.subscription_plan = 'Pro+' THEN 2000
            WHEN p.subscription_plan = 'Power' THEN 10000
        END as plan_credits,
        p.user_id,
        ROUND(SUM(CAST(c.line_item_usage_amount AS double)), 2) as total_credits
    FROM cur_db.hourly_cur c
    JOIN user_plans p ON SPLIT_PART(c.line_item_resource_id, 'user/', 2) = p.user_id
    WHERE c.billing_period = '2026-02'
        AND c.line_item_product_code = 'Kiro'
        AND c.line_item_operation = 'Credits'
        AND c.line_item_line_item_type = 'Usage'
    GROUP BY p.subscription_plan, p.user_id
)
SELECT
    subscription_plan, plan_credits, user_id, total_credits,
    ROUND(total_credits - plan_credits, 2) as overage_credits,
    ROUND((total_credits - plan_credits) * 0.04, 2) as overage_cost_usd
FROM user_usage
WHERE total_credits > plan_credits
ORDER BY overage_credits DESC;
```

### 5、Kiro 全账户月度费用汇总（含 EDP 折扣）

```sql
SELECT
    billing_period,
    COUNT(DISTINCT CASE WHEN line_item_line_item_type = 'Usage' THEN line_item_resource_id END) as total_users,
    ROUND(SUM(CASE WHEN line_item_operation = 'monthly-subscription' AND line_item_line_item_type = 'Usage'
              THEN CAST(line_item_blended_cost AS double) ELSE 0 END), 2) as subscription_cost,
    ROUND(SUM(CASE WHEN line_item_operation = 'Credits' AND line_item_line_item_type = 'Usage'
              THEN CAST(line_item_blended_cost AS double) ELSE 0 END), 2) as overage_cost,
    ROUND(SUM(CASE WHEN line_item_line_item_type = 'EdpDiscount'
              THEN CAST(line_item_unblended_cost AS double) ELSE 0 END), 2) as edp_discount,
    ROUND(SUM(CASE WHEN line_item_line_item_type = 'Usage'
              THEN CAST(line_item_blended_cost AS double) ELSE 0 END), 2) as total_blended_cost,
    ROUND(SUM(CASE WHEN line_item_line_item_type != 'Tax'
              THEN CAST(line_item_unblended_cost AS double) ELSE 0 END), 2) as net_cost,
    ROUND(SUM(CASE WHEN line_item_operation = 'Credits' AND line_item_line_item_type = 'Usage'
              THEN CAST(line_item_usage_amount AS double) ELSE 0 END), 2) as total_credits_consumed
FROM cur_db.hourly_cur
WHERE line_item_product_code = 'Kiro'
    AND line_item_line_item_type != 'Tax'
GROUP BY billing_period
ORDER BY billing_period;
```


## 四、建立用户名和用户 ID 的映射关系

CUR 中的 `line_item_resource_id` 是 Identity Center 的用户 ARN（如 `arn:aws:identitystore:::user/24d884e8-...`），需要关联 Identity Center 用户表才能显示用户名和邮箱。

### 1、查询 Identity Center 实例 ID

```bash
aws sso-admin list-instances --region us-east-1 --profile <your-aws-profile>
```

Identity Store ID: `<your-identity-store-id>`

### 2、导出用户清单到 JSONL 文件

```bash
aws identitystore list-users \
  --identity-store-id <your-identity-store-id> \
  --region us-east-1 \
  --profile <your-aws-profile> \
  --query 'Users[*].{Username:UserName,UserId:UserId,DisplayName:DisplayName,Email:Emails[0].Value}' \
  --output json | python3 -c "
import sys, json
[print(json.dumps(u)) for u in json.load(sys.stdin)]
" > user-list.jsonl
```

> 当前共 N 个用户。用户名格式: `employee-id@your-saml-domain.com`，DisplayName: `employee-id_display-name`

### 3、上传到 S3 并创建 Athena 映射表

```bash
aws s3 cp user-list.jsonl s3://hcms-hourly-bill-<your-account-id>/identity-center-users/user-list.jsonl \
  --profile <your-aws-profile>
```

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS cur_db.identity_center_users (
    Username string,
    UserId string,
    DisplayName string,
    Email string
)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://hcms-hourly-bill-<your-account-id>/identity-center-users/';
```

验证：

```sql
SELECT * FROM cur_db.identity_center_users LIMIT 5;
```

## 五、将 CUR 查询结果和用户映射表关联输出（Kiro）

### 1、查询每个用户的完整费用概览（订阅费 + Credit 用量 + 超额费 = 总费用）

```sql
WITH user_plans AS (
    SELECT DISTINCT
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        CASE
            WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
            WHEN product_usagetype LIKE '%Power%' THEN 'Power'
            WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
        END as subscription_plan
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_operation = 'monthly-subscription'
        AND line_item_line_item_type = 'Usage'
)
SELECT
    p.subscription_plan,
    CASE
        WHEN p.subscription_plan = 'Pro' THEN 1000
        WHEN p.subscription_plan = 'Pro+' THEN 2000
        WHEN p.subscription_plan = 'Power' THEN 10000
    END as plan_credits,
    u.displayname,
    u.email,
    ROUND(SUM(CASE WHEN c.line_item_operation = 'Credits' AND c.line_item_line_item_type = 'Usage'
              THEN CAST(c.line_item_usage_amount AS double) ELSE 0 END), 2) as total_credits_used,
    ROUND(SUM(CASE WHEN c.line_item_operation = 'monthly-subscription' AND c.line_item_line_item_type = 'Usage'
              THEN CAST(c.line_item_blended_cost AS double) ELSE 0 END), 2) as subscription_cost,
    ROUND(SUM(CASE WHEN c.line_item_operation = 'Credits' AND c.line_item_line_item_type = 'Usage'
              THEN CAST(c.line_item_blended_cost AS double) ELSE 0 END), 2) as overage_cost,
    ROUND(SUM(CASE WHEN c.line_item_line_item_type = 'Usage'
              THEN CAST(c.line_item_blended_cost AS double) ELSE 0 END), 2) as total_cost
FROM cur_db.hourly_cur c
JOIN user_plans p ON SPLIT_PART(c.line_item_resource_id, 'user/', 2) = p.user_id
LEFT JOIN cur_db.identity_center_users u ON p.user_id = u.userid
WHERE c.billing_period = '2026-02'
    AND c.line_item_product_code = 'Kiro'
    AND c.line_item_line_item_type = 'Usage'
GROUP BY p.subscription_plan, u.displayname, u.email
ORDER BY total_cost DESC;
```

### 2、查询超额用户及超额费用明细（关联用户名）

```sql
WITH user_plans AS (
    SELECT DISTINCT
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        CASE
            WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
            WHEN product_usagetype LIKE '%Power%' THEN 'Power'
            WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
        END as subscription_plan
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_operation = 'monthly-subscription'
        AND line_item_line_item_type = 'Usage'
),
user_usage AS (
    SELECT
        p.subscription_plan,
        CASE WHEN p.subscription_plan = 'Pro' THEN 1000 WHEN p.subscription_plan = 'Pro+' THEN 2000
             WHEN p.subscription_plan = 'Power' THEN 10000 END as plan_credits,
        p.user_id,
        SUM(CAST(c.line_item_usage_amount AS double)) as total_credits,
        SUM(CAST(c.line_item_blended_cost AS double)) as overage_cost
    FROM cur_db.hourly_cur c
    JOIN user_plans p ON SPLIT_PART(c.line_item_resource_id, 'user/', 2) = p.user_id
    WHERE c.billing_period = '2026-02'
        AND c.line_item_product_code = 'Kiro'
        AND c.line_item_operation = 'Credits'
        AND c.line_item_line_item_type = 'Usage'
    GROUP BY p.subscription_plan, p.user_id
)
SELECT
    uu.subscription_plan, uu.plan_credits,
    u.displayname, u.email,
    ROUND(uu.total_credits, 2) as total_credits,
    ROUND(uu.total_credits - uu.plan_credits, 2) as overage_credits,
    ROUND(uu.overage_cost, 2) as overage_cost
FROM user_usage uu
LEFT JOIN cur_db.identity_center_users u ON uu.user_id = u.userid
WHERE uu.total_credits > uu.plan_credits
ORDER BY overage_credits DESC;
```

### 3、查询全年每个用户每月的费用情况（含 EDP 折扣）

```sql
WITH user_plans AS (
    SELECT DISTINCT
        billing_period,
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        CASE
            WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
            WHEN product_usagetype LIKE '%Power%' THEN 'Power'
            WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
        END as subscription_plan
    FROM cur_db.hourly_cur
    WHERE line_item_product_code = 'Kiro'
        AND line_item_operation = 'monthly-subscription'
        AND line_item_line_item_type = 'Usage'
)
SELECT
    c.billing_period,
    u.displayname, u.email,
    p.subscription_plan,
    ROUND(SUM(CASE WHEN c.line_item_operation = 'Credits' AND c.line_item_line_item_type = 'Usage'
              THEN CAST(c.line_item_usage_amount AS double) ELSE 0 END), 2) as used_credits,
    ROUND(SUM(CASE WHEN c.line_item_operation = 'monthly-subscription' AND c.line_item_line_item_type = 'Usage'
              THEN CAST(c.line_item_blended_cost AS double) ELSE 0 END), 2) as subscription_cost,
    ROUND(SUM(CASE WHEN c.line_item_operation = 'Credits' AND c.line_item_line_item_type = 'Usage'
              THEN CAST(c.line_item_blended_cost AS double) ELSE 0 END), 2) as overage_cost,
    ROUND(SUM(CASE WHEN c.line_item_line_item_type = 'Usage'
              THEN CAST(c.line_item_blended_cost AS double) ELSE 0 END), 2) as total_cost
FROM cur_db.hourly_cur c
JOIN user_plans p
    ON SPLIT_PART(c.line_item_resource_id, 'user/', 2) = p.user_id
    AND c.billing_period = p.billing_period
LEFT JOIN cur_db.identity_center_users u ON p.user_id = u.userid
WHERE c.line_item_product_code = 'Kiro'
    AND c.line_item_line_item_type = 'Usage'
GROUP BY c.billing_period, u.displayname, u.email, p.subscription_plan
ORDER BY u.displayname, c.billing_period
LIMIT 50;
```

### 4、查询指定月份每个用户每天的费用情况

```sql
WITH user_plans AS (
    SELECT DISTINCT
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        CASE
            WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
            WHEN product_usagetype LIKE '%Power%' THEN 'Power'
            WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
        END as subscription_plan
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_operation = 'monthly-subscription'
        AND line_item_line_item_type = 'Usage'
)
SELECT
    DATE(CAST(c.line_item_usage_start_date AS timestamp)) as usage_date,
    u.displayname, u.email,
    p.subscription_plan,
    ROUND(SUM(CASE WHEN c.line_item_operation = 'Credits'
              THEN CAST(c.line_item_usage_amount AS double) ELSE 0 END), 2) as daily_credits,
    ROUND(SUM(CASE WHEN c.line_item_operation = 'monthly-subscription'
              THEN CAST(c.line_item_blended_cost AS double) ELSE 0 END), 2) as daily_subscription_cost,
    ROUND(SUM(CASE WHEN c.line_item_operation = 'Credits'
              THEN CAST(c.line_item_blended_cost AS double) ELSE 0 END), 2) as daily_overage_cost,
    ROUND(SUM(CAST(c.line_item_blended_cost AS double)), 2) as daily_total_cost
FROM cur_db.hourly_cur c
JOIN user_plans p ON SPLIT_PART(c.line_item_resource_id, 'user/', 2) = p.user_id
LEFT JOIN cur_db.identity_center_users u ON p.user_id = u.userid
WHERE c.billing_period = '2026-02'
    AND c.line_item_product_code = 'Kiro'
    AND c.line_item_line_item_type = 'Usage'
GROUP BY DATE(CAST(c.line_item_usage_start_date AS timestamp)), u.displayname, u.email, p.subscription_plan
ORDER BY u.displayname, usage_date;
```

### 5、查询每月 TOP 5 费用用户

```sql
WITH user_plans AS (
    SELECT DISTINCT
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        CASE
            WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
            WHEN product_usagetype LIKE '%Power%' THEN 'Power'
            WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
        END as subscription_plan
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_operation = 'monthly-subscription'
        AND line_item_line_item_type = 'Usage'
)
SELECT
    ROW_NUMBER() OVER (ORDER BY SUM(CAST(c.line_item_blended_cost AS double)) DESC) as rank,
    u.displayname, u.email,
    p.subscription_plan,
    ROUND(SUM(CASE WHEN c.line_item_operation = 'Credits'
              THEN CAST(c.line_item_usage_amount AS double) ELSE 0 END), 2) as used_credits,
    ROUND(SUM(CAST(c.line_item_blended_cost AS double)), 2) as total_cost
FROM cur_db.hourly_cur c
JOIN user_plans p ON SPLIT_PART(c.line_item_resource_id, 'user/', 2) = p.user_id
LEFT JOIN cur_db.identity_center_users u ON p.user_id = u.userid
WHERE c.billing_period = '2026-02'
    AND c.line_item_product_code = 'Kiro'
    AND c.line_item_line_item_type = 'Usage'
GROUP BY u.displayname, u.email, p.subscription_plan
ORDER BY total_cost DESC
LIMIT 5;
```

## 六、使用 Athena 查询 CUR 数据获取 Q Developer 使用量

### 1、查询当月 Q Developer 订阅明细

```sql
SELECT identity_time_interval as time_range,
    line_item_operation as cost_type,
    ROUND(CAST(line_item_usage_amount AS double), 2) as usage_amount,
    product_usagetype as usage_type,
    line_item_line_item_description as description,
    line_item_resource_id as user_id,
    CAST(line_item_blended_cost AS double) as blended_cost
FROM cur_db.hourly_cur
WHERE billing_period = '2026-02'
    AND line_item_product_code = 'AmazonQ'
    AND line_item_operation = 'number-q-dev-subscriptions'
    AND line_item_line_item_type = 'Usage'
ORDER BY time_range DESC, usage_type
LIMIT 50;
```

### 2、按用户汇总 Q Developer 月度费用（关联用户名）

```sql
SELECT
    u.displayname, u.email,
    COUNT(DISTINCT DATE(CAST(c.line_item_usage_start_date AS timestamp))) as subscription_days,
    ROUND(SUM(CAST(c.line_item_blended_cost AS double)), 2) as total_cost
FROM cur_db.hourly_cur c
LEFT JOIN cur_db.identity_center_users u
    ON SPLIT_PART(c.line_item_resource_id, 'user/', 2) = u.userid
WHERE c.billing_period = '2026-02'
    AND c.line_item_product_code = 'AmazonQ'
    AND c.line_item_operation = 'number-q-dev-subscriptions'
    AND c.line_item_line_item_type = 'Usage'
GROUP BY u.displayname, u.email
ORDER BY total_cost DESC;
```

### 3、Q Developer 全账户月度费用汇总

```sql
SELECT
    billing_period,
    COUNT(DISTINCT line_item_resource_id) as total_users,
    ROUND(SUM(CAST(line_item_blended_cost AS double)), 2) as total_cost
FROM cur_db.hourly_cur
WHERE line_item_product_code = 'AmazonQ'
    AND line_item_operation = 'number-q-dev-subscriptions'
    AND line_item_line_item_type = 'Usage'
GROUP BY billing_period
ORDER BY billing_period;
```

## 七、Kiro + Q Developer 合并查询（一站式费用总览）

> 以下查询将 Kiro 和 Q Developer 的数据合并到同一结果集中，方便一次性查看所有 AI 开发工具的费用情况。
> 全部 7 个 SQL 已实际验证通过，CSV 结果文件在 `query-results-csv-v2/` 文件夹中。
>
> **费用分类规则（放弃 Tax 行）：**
> - `line_item_line_item_type = 'Usage'` → 实际费用（blended_cost = unblended_cost）
> - `line_item_line_item_type = 'EdpDiscount'` → EDP 折扣（blended_cost=0, unblended_cost=负值）
>   - Kiro 的 EdpDiscount 按 `line_item_operation` 拆分为 `monthly-subscription` 和 `Credits` 两类
>   - AmazonQ 的 EdpDiscount 对应 `number-q-dev-subscriptions`
> - Enterprise Support 为独立费用项（`line_item_product_code LIKE '%Support%'`）

### 1、每个用户的完整费用概览（Kiro + Q Developer 合并）

> CSV 结果: `7-1-user-cost-overview.csv`

```sql
WITH kiro_plans AS (
    SELECT DISTINCT
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        CASE
            WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
            WHEN product_usagetype LIKE '%Power%' THEN 'Power'
            WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
        END as plan
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_operation = 'monthly-subscription'
        AND line_item_line_item_type = 'Usage'
),
all_data AS (
    SELECT 'Kiro' as product,
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        line_item_operation as op,
        CAST(line_item_usage_amount AS double) as usage_amt,
        CAST(line_item_blended_cost AS double) as cost
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_line_item_type = 'Usage'
    UNION ALL
    SELECT 'Q Developer',
        SPLIT_PART(line_item_resource_id, 'user/', 2),
        'subscription',
        CAST(line_item_usage_amount AS double),
        CAST(line_item_blended_cost AS double)
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'AmazonQ'
        AND line_item_operation = 'number-q-dev-subscriptions'
        AND line_item_line_item_type = 'Usage'
)
SELECT
    a.product,
    u.displayname,
    u.email,
    COALESCE(kp.plan, 'Pro') as plan,
    ROUND(SUM(CASE WHEN a.op = 'Credits' THEN a.usage_amt ELSE 0 END), 2) as credits_used,
    ROUND(SUM(CASE WHEN a.op IN ('monthly-subscription','subscription')
              THEN a.cost ELSE 0 END), 2) as subscription_cost,
    ROUND(SUM(CASE WHEN a.op = 'Credits'
              THEN a.cost ELSE 0 END), 2) as overage_cost,
    ROUND(SUM(a.cost), 2) as total_cost
FROM all_data a
LEFT JOIN kiro_plans kp ON a.user_id = kp.user_id AND a.product = 'Kiro'
LEFT JOIN cur_db.identity_center_users u ON a.user_id = u.userid
GROUP BY a.product, u.displayname, u.email, COALESCE(kp.plan, 'Pro')
ORDER BY a.product, total_cost DESC;
```

验证结果（2026-02，共 851 行，前 5 行示例）：

| # | product | displayname | email | plan | credits_used | subscription | overage | total_cost |
|---|---------|-------------|-------|------|-------------|-------------|---------|-----------|
| 1 | Kiro | UserA_示例用户 | user1@example.com | Pro | 7,321.64 | 20.00 | 252.87 | 272.87 |
| 2 | Kiro | UserB_示例用户 | user2@example.com | Pro | 3,193.00 | 20.00 | 87.72 | 107.72 |
| 3 | Kiro | UserC_示例用户 | user3@example.com | Pro | 3,148.98 | 20.00 | 85.96 | 105.96 |
| 4 | Kiro | UserD_示例用户 | user4@example.com | Pro | 2,801.96 | 20.00 | 72.08 | 92.08 |
| 5 | Kiro | UserE_示例用户 | user5@example.com | Pro | 2,291.69 | 19.24 | 51.67 | 70.91 |

> EDP 折扣为账户级别，不分摊到用户。用户级别的 blended_cost = unblended_cost。

### 2、合并超额用户查询

> CSV 结果: `7-2-overage-users.csv`

```sql
WITH kiro_plans AS (
    SELECT DISTINCT
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        CASE
            WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
            WHEN product_usagetype LIKE '%Power%' THEN 'Power'
            WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
        END as plan
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_operation = 'monthly-subscription'
        AND line_item_line_item_type = 'Usage'
),
kiro_usage AS (
    SELECT
        SPLIT_PART(c.line_item_resource_id, 'user/', 2) as user_id,
        kp.plan,
        CASE WHEN kp.plan = 'Pro' THEN 1000 WHEN kp.plan = 'Pro+' THEN 2000
             WHEN kp.plan = 'Power' THEN 10000 END as plan_credits,
        SUM(CAST(c.line_item_usage_amount AS double)) as total_credits,
        SUM(CAST(c.line_item_blended_cost AS double)) as overage_cost
    FROM cur_db.hourly_cur c
    JOIN kiro_plans kp ON SPLIT_PART(c.line_item_resource_id, 'user/', 2) = kp.user_id
    WHERE c.billing_period = '2026-02'
        AND c.line_item_product_code = 'Kiro'
        AND c.line_item_operation = 'Credits'
        AND c.line_item_line_item_type = 'Usage'
    GROUP BY SPLIT_PART(c.line_item_resource_id, 'user/', 2), kp.plan
)
SELECT
    'Kiro' as product,
    u.displayname,
    u.email,
    ku.plan,
    ku.plan_credits,
    ROUND(ku.total_credits, 2) as credits_used,
    ROUND(ku.total_credits - ku.plan_credits, 2) as overage_credits,
    ROUND(ku.overage_cost, 2) as overage_cost
FROM kiro_usage ku
LEFT JOIN cur_db.identity_center_users u ON ku.user_id = u.userid
WHERE ku.total_credits > ku.plan_credits
ORDER BY overage_credits DESC;
```

验证结果（2026-02，共 36 个超额用户，前 5 行示例）：

| # | product | displayname | email | plan | plan_credits | credits_used | overage_credits | overage_cost |
|---|---------|-------------|-------|------|-------------|-------------|----------------|-------------|
| 1 | Kiro | UserA_示例用户 | user1@example.com | Pro | 1,000 | 7,321.64 | 6,321.64 | $252.87 |
| 2 | Kiro | UserB_示例用户 | user2@example.com | Pro | 1,000 | 3,193.00 | 2,193.00 | $87.72 |
| 3 | Kiro | UserC_示例用户 | user3@example.com | Pro | 1,000 | 3,148.98 | 2,148.98 | $85.96 |
| 4 | Kiro | UserD_示例用户 | user4@example.com | Pro | 1,000 | 2,801.96 | 1,801.96 | $72.08 |
| 5 | Kiro | UserE_示例用户 | user5@example.com | Pro | 1,000 | 2,291.69 | 1,291.69 | $51.67 |

> Q Developer 目前为纯订阅制（$19/月/用户），无 Credit 超额机制，因此不会出现在超额查询中。

### 3、全年月度费用趋势（Kiro + Q Developer 并排，EDP 拆分 + Enterprise Support）

> CSV 结果: `7-3-monthly-trend-edp-split.csv`

```sql
WITH kiro_monthly AS (
    SELECT billing_period,
        COUNT(DISTINCT CASE WHEN line_item_line_item_type = 'Usage' THEN line_item_resource_id END) as users,
        ROUND(SUM(CASE WHEN line_item_line_item_type = 'Usage' AND line_item_operation = 'monthly-subscription'
                  THEN CAST(line_item_blended_cost AS double) ELSE 0 END), 2) as subscription_cost,
        ROUND(SUM(CASE WHEN line_item_line_item_type = 'Usage' AND line_item_operation = 'Credits'
                  THEN CAST(line_item_blended_cost AS double) ELSE 0 END), 2) as overage_cost,
        ROUND(SUM(CASE WHEN line_item_line_item_type = 'EdpDiscount' AND line_item_operation = 'monthly-subscription'
                  THEN CAST(line_item_unblended_cost AS double) ELSE 0 END), 2) as edp_subscription,
        ROUND(SUM(CASE WHEN line_item_line_item_type = 'EdpDiscount' AND line_item_operation = 'Credits'
                  THEN CAST(line_item_unblended_cost AS double) ELSE 0 END), 2) as edp_credits,
        ROUND(SUM(CASE WHEN line_item_line_item_type = 'Usage' AND line_item_operation = 'Credits'
                  THEN CAST(line_item_usage_amount AS double) ELSE 0 END), 2) as credits_consumed
    FROM cur_db.hourly_cur
    WHERE line_item_product_code = 'Kiro'
        AND line_item_line_item_type IN ('Usage', 'EdpDiscount')
    GROUP BY billing_period
),
qdev_monthly AS (
    SELECT billing_period,
        COUNT(DISTINCT CASE WHEN line_item_line_item_type = 'Usage' THEN line_item_resource_id END) as users,
        ROUND(SUM(CASE WHEN line_item_line_item_type = 'Usage'
                  THEN CAST(line_item_blended_cost AS double) ELSE 0 END), 2) as subscription_cost,
        ROUND(SUM(CASE WHEN line_item_line_item_type = 'EdpDiscount'
                  THEN CAST(line_item_unblended_cost AS double) ELSE 0 END), 2) as edp_discount
    FROM cur_db.hourly_cur
    WHERE line_item_product_code = 'AmazonQ'
        AND line_item_operation = 'number-q-dev-subscriptions'
        AND line_item_line_item_type IN ('Usage', 'EdpDiscount')
    GROUP BY billing_period
),
support_monthly AS (
    SELECT billing_period,
        ROUND(SUM(CAST(line_item_blended_cost AS double)), 2) as support_cost
    FROM cur_db.hourly_cur
    WHERE line_item_product_code LIKE '%Support%'
        AND line_item_line_item_type = 'Usage'
    GROUP BY billing_period
)
SELECT
    COALESCE(k.billing_period, q.billing_period) as billing_period,
    COALESCE(k.users, 0) as kiro_users,
    COALESCE(k.subscription_cost, 0) as kiro_subscription,
    COALESCE(k.overage_cost, 0) as kiro_overage,
    COALESCE(k.edp_subscription, 0) as kiro_edp_sub,
    COALESCE(k.edp_credits, 0) as kiro_edp_credits,
    COALESCE(k.credits_consumed, 0) as kiro_credits_consumed,
    COALESCE(q.users, 0) as qdev_users,
    COALESCE(q.subscription_cost, 0) as qdev_subscription,
    COALESCE(q.edp_discount, 0) as qdev_edp,
    COALESCE(s.support_cost, 0) as enterprise_support,
    COALESCE(k.subscription_cost,0) + COALESCE(k.overage_cost,0)
        + COALESCE(q.subscription_cost,0) + COALESCE(s.support_cost,0) as total_blended,
    COALESCE(k.subscription_cost,0) + COALESCE(k.overage_cost,0)
        + COALESCE(k.edp_subscription,0) + COALESCE(k.edp_credits,0)
        + COALESCE(q.subscription_cost,0) + COALESCE(q.edp_discount,0)
        + COALESCE(s.support_cost,0) as total_net
FROM kiro_monthly k
FULL OUTER JOIN qdev_monthly q ON k.billing_period = q.billing_period
LEFT JOIN support_monthly s ON COALESCE(k.billing_period, q.billing_period) = s.billing_period
ORDER BY billing_period;
```

验证结果（全量月度数据）：

| billing_period | kiro_users | kiro_subscription | kiro_overage | kiro_edp_sub | kiro_edp_credits | qdev_users | qdev_subscription | qdev_edp | enterprise_support | total_blended | total_net |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2025-11 | 0 | 0.00 | 0.00 | 0.00 | 0.00 | 344 | 5,811.31 | 0.00 | 587.36 | 6,398.67 | 6,398.67 |
| 2025-12 | 265 | 2,949.70 | 152.13 | 0.00 | 0.00 | 477 | 3,963.23 | 0.00 | 13.99 | 7,079.05 | 7,079.05 |
| 2026-01 | 532 | 8,546.82 | 1,347.86 | 0.00 | 0.00 | 242 | 4,362.86 | 0.00 | 0.00 | 14,257.54 | 14,257.54 |
| 2026-02 | 607 | 11,512.92 | 1,133.26 | -1,439.11 | -141.66 | 244 | 4,546.07 | -568.26 | 1,090.35 | 18,282.60 | 16,133.57 |
| 2026-03 | 846 | 0.00 | 3,127.20 | -2,067.25 | -390.90 | 236 | 3,123.95 | -390.49 | 1,451.85 | 7,703.00 | 4,854.36 |

> EDP 折扣从 2026-02 开始出现。2026-03 的 kiro_subscription=0 是因为当月数据尚未完全结算。

### 4、每个用户跨产品月度费用明细

> CSV 结果: `7-4-user-monthly-detail.csv`

```sql
WITH all_data AS (
    SELECT 'Kiro' as product, billing_period,
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        line_item_operation as op,
        CAST(line_item_usage_amount AS double) as usage_amt,
        CAST(line_item_blended_cost AS double) as cost
    FROM cur_db.hourly_cur
    WHERE line_item_product_code = 'Kiro'
        AND line_item_line_item_type = 'Usage'
    UNION ALL
    SELECT 'Q Developer', billing_period,
        SPLIT_PART(line_item_resource_id, 'user/', 2),
        'subscription',
        CAST(line_item_usage_amount AS double),
        CAST(line_item_blended_cost AS double)
    FROM cur_db.hourly_cur
    WHERE line_item_product_code = 'AmazonQ'
        AND line_item_operation = 'number-q-dev-subscriptions'
        AND line_item_line_item_type = 'Usage'
)
SELECT
    a.billing_period,
    u.displayname,
    u.email,
    ROUND(SUM(CASE WHEN a.product = 'Kiro' AND a.op = 'Credits' THEN a.usage_amt ELSE 0 END), 2) as kiro_credits,
    ROUND(SUM(CASE WHEN a.product = 'Kiro' THEN a.cost ELSE 0 END), 2) as kiro_cost,
    ROUND(SUM(CASE WHEN a.product = 'Q Developer' THEN a.cost ELSE 0 END), 2) as qdev_cost,
    ROUND(SUM(a.cost), 2) as total_cost
FROM all_data a
LEFT JOIN cur_db.identity_center_users u ON a.user_id = u.userid
GROUP BY a.billing_period, u.displayname, u.email
ORDER BY u.displayname, a.billing_period;
```

验证结果（全量数据，前 5 行示例）：

| # | billing_period | displayname | email | kiro_credits | kiro_cost | qdev_cost | total_cost |
|---|---------------|-------------|-------|-------------|----------|----------|-----------|
| 1 | 2026-03 | UserI_示例用户 | user10@example.com | 102.23 | 0.00 | 0.00 | 0.00 |
| 2 | 2026-03 | UserJ_示例用户 | user11@example.com | 47.65 | 0.00 | 0.00 | 0.00 |
| 3 | 2026-01 | UserH_示例用户 | user8@example.com | 0.18 | 10.65 | 0.00 | 10.65 |
| 4 | 2026-02 | UserH_示例用户 | user8@example.com | 0.68 | 20.00 | 0.00 | 20.00 |
| 5 | 2026-02 | UserK_示例用户 | user9@example.com | 642.49 | 13.53 | 0.00 | 13.53 |

> 注：2026-03 部分用户 kiro_cost=0 是因为当月数据尚未完全结算（subscription 费用未出账）。

### 5、同时使用 Kiro 和 Q Developer 的用户（交叉用户分析）

> CSV 结果: `7-5-cross-product-users.csv`

```sql
WITH kiro_users AS (
    SELECT DISTINCT SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_line_item_type = 'Usage'
),
qdev_users AS (
    SELECT DISTINCT SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'AmazonQ'
        AND line_item_operation = 'number-q-dev-subscriptions'
        AND line_item_line_item_type = 'Usage'
)
SELECT
    u.displayname,
    u.email,
    CASE WHEN k.user_id IS NOT NULL THEN 'Y' ELSE '' END as uses_kiro,
    CASE WHEN q.user_id IS NOT NULL THEN 'Y' ELSE '' END as uses_qdev,
    CASE
        WHEN k.user_id IS NOT NULL AND q.user_id IS NOT NULL THEN 'Both'
        WHEN k.user_id IS NOT NULL THEN 'Kiro Only'
        ELSE 'Q Developer Only'
    END as usage_pattern
FROM kiro_users k
FULL OUTER JOIN qdev_users q ON k.user_id = q.user_id
LEFT JOIN cur_db.identity_center_users u
    ON COALESCE(k.user_id, q.user_id) = u.userid
ORDER BY usage_pattern, u.displayname;
```

验证结果（2026-02，共 847 个用户）：

| usage_pattern | 用户数 |
|---|---|
| Both（同时使用 Kiro + Q Developer） | 4 |
| Kiro Only | 603 |
| Q Developer Only | 240 |

示例数据：

| # | displayname | email | uses_kiro | uses_qdev | usage_pattern |
|---|-------------|-------|-----------|-----------|--------------|
| 1 | UserF_示例用户 | user6@example.com | Y | Y | Both |
| 2 | UserG_示例用户 | user7@example.com | Y | Y | Both |
| 3 | UserH_示例用户 | user8@example.com | Y | | Kiro Only |

### 6、查询指定月份跨产品每个用户每天的费用情况

> CSV 结果: `7-6-daily-cross-product.csv`
> ⚠️ CUR V2 的时间戳格式为 ISO 8601（如 `2026-02-01T01:00:00.000Z`），需使用 `from_iso8601_timestamp()` 而非 `CAST(... AS timestamp)`。

```sql
WITH kiro_plans AS (
    SELECT DISTINCT
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        CASE
            WHEN product_usagetype LIKE '%Pro+%' THEN 'Pro+'
            WHEN product_usagetype LIKE '%Power%' THEN 'Power'
            WHEN product_usagetype LIKE '%Pro%' THEN 'Pro'
        END as plan
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_operation = 'monthly-subscription'
        AND line_item_line_item_type = 'Usage'
),
all_data AS (
    SELECT 'Kiro' as product,
        SPLIT_PART(line_item_resource_id, 'user/', 2) as user_id,
        from_iso8601_timestamp(line_item_usage_start_date) as usage_ts,
        line_item_operation as op,
        CAST(line_item_usage_amount AS double) as usage_amt,
        CAST(line_item_blended_cost AS double) as cost
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'Kiro'
        AND line_item_line_item_type = 'Usage'
    UNION ALL
    SELECT 'Q Developer',
        SPLIT_PART(line_item_resource_id, 'user/', 2),
        from_iso8601_timestamp(line_item_usage_start_date),
        'subscription',
        CAST(line_item_usage_amount AS double),
        CAST(line_item_blended_cost AS double)
    FROM cur_db.hourly_cur
    WHERE billing_period = '2026-02'
        AND line_item_product_code = 'AmazonQ'
        AND line_item_operation = 'number-q-dev-subscriptions'
        AND line_item_line_item_type = 'Usage'
)
SELECT
    DATE(a.usage_ts) as usage_date,
    u.displayname,
    u.email,
    COALESCE(kp.plan, 'QDevPro') as subscription_plan,
    ROUND(SUM(CASE WHEN a.product = 'Kiro' AND a.op = 'Credits'
              THEN a.usage_amt ELSE 0 END), 2) as kiro_daily_credits,
    ROUND(SUM(CASE WHEN a.product = 'Kiro' AND a.op = 'monthly-subscription'
              THEN a.cost ELSE 0 END), 2) as kiro_subscription_cost,
    ROUND(SUM(CASE WHEN a.product = 'Kiro' AND a.op = 'Credits'
              THEN a.cost ELSE 0 END), 2) as kiro_overage_cost,
    ROUND(SUM(CASE WHEN a.product = 'Q Developer'
              THEN a.cost ELSE 0 END), 2) as qdev_subscription_cost,
    ROUND(SUM(a.cost), 2) as daily_total_cost
FROM all_data a
LEFT JOIN kiro_plans kp ON a.user_id = kp.user_id
LEFT JOIN cur_db.identity_center_users u ON a.user_id = u.userid
GROUP BY DATE(a.usage_ts), u.displayname, u.email, COALESCE(kp.plan, 'QDevPro')
ORDER BY u.displayname, usage_date;
```

验证结果（2026-02，前 5 行示例）：

| # | usage_date | displayname | email | plan | kiro_daily_credits | kiro_subscription | kiro_overage | qdev_subscription | daily_total |
|---|-----------|-------------|-------|------|-------------------|------------------|-------------|------------------|------------|
| 1 | 2026-02-01 | UserH_示例用户 | user8@example.com | Pro | 0.00 | 0.71 | 0.00 | 0.00 | 0.71 |
| 2 | 2026-02-02 | UserH_示例用户 | user8@example.com | Pro | 0.00 | 0.71 | 0.00 | 0.00 | 0.71 |
| 3 | 2026-02-03 | UserH_示例用户 | user8@example.com | Pro | 0.00 | 0.71 | 0.00 | 0.00 | 0.71 |
| 4 | 2026-02-04 | UserH_示例用户 | user8@example.com | Pro | 0.00 | 0.71 | 0.00 | 0.00 | 0.71 |
| 5 | 2026-02-05 | UserH_示例用户 | user8@example.com | Pro | 0.00 | 0.71 | 0.00 | 0.00 | 0.71 |

> Pro Plan 每日订阅费 = $20/月 ÷ 28天 ≈ $0.71/天。

### 7、费用分类明细（EDP 拆分 + Enterprise Support）

> CSV 结果: `7-7-cost-breakdown.csv`
> 此查询按费用类别展示 blended_cost、EDP 折扣和 net_cost 的完整对账。

```sql
SELECT 'Kiro subscription' as category,
    ROUND(SUM(CASE WHEN line_item_line_item_type = 'Usage'
              THEN CAST(line_item_blended_cost AS double) ELSE 0 END), 2) as blended_cost,
    ROUND(SUM(CASE WHEN line_item_line_item_type = 'EdpDiscount'
              THEN CAST(line_item_unblended_cost AS double) ELSE 0 END), 2) as edp_discount,
    ROUND(SUM(CAST(line_item_unblended_cost AS double)), 2) as net_cost
FROM cur_db.hourly_cur
WHERE billing_period = '2026-02'
    AND line_item_product_code = 'Kiro'
    AND line_item_operation = 'monthly-subscription'
    AND line_item_line_item_type IN ('Usage', 'EdpDiscount')
UNION ALL
SELECT 'Kiro overage (Credits)',
    ROUND(SUM(CASE WHEN line_item_line_item_type = 'Usage'
              THEN CAST(line_item_blended_cost AS double) ELSE 0 END), 2),
    ROUND(SUM(CASE WHEN line_item_line_item_type = 'EdpDiscount'
              THEN CAST(line_item_unblended_cost AS double) ELSE 0 END), 2),
    ROUND(SUM(CAST(line_item_unblended_cost AS double)), 2)
FROM cur_db.hourly_cur
WHERE billing_period = '2026-02'
    AND line_item_product_code = 'Kiro'
    AND line_item_operation = 'Credits'
    AND line_item_line_item_type IN ('Usage', 'EdpDiscount')
UNION ALL
SELECT 'Q Developer subscription',
    ROUND(SUM(CASE WHEN line_item_line_item_type = 'Usage'
              THEN CAST(line_item_blended_cost AS double) ELSE 0 END), 2),
    ROUND(SUM(CASE WHEN line_item_line_item_type = 'EdpDiscount'
              THEN CAST(line_item_unblended_cost AS double) ELSE 0 END), 2),
    ROUND(SUM(CAST(line_item_unblended_cost AS double)), 2)
FROM cur_db.hourly_cur
WHERE billing_period = '2026-02'
    AND line_item_product_code = 'AmazonQ'
    AND line_item_operation = 'number-q-dev-subscriptions'
    AND line_item_line_item_type IN ('Usage', 'EdpDiscount')
UNION ALL
SELECT 'Enterprise Support',
    ROUND(SUM(CAST(line_item_blended_cost AS double)), 2),
    0,
    ROUND(SUM(CAST(line_item_unblended_cost AS double)), 2)
FROM cur_db.hourly_cur
WHERE billing_period = '2026-02'
    AND line_item_product_code LIKE '%Support%'
    AND line_item_line_item_type = 'Usage'
UNION ALL
SELECT 'TOTAL',
    ROUND(SUM(CASE WHEN line_item_line_item_type = 'Usage'
              THEN CAST(line_item_blended_cost AS double) ELSE 0 END), 2),
    ROUND(SUM(CASE WHEN line_item_line_item_type = 'EdpDiscount'
              THEN CAST(line_item_unblended_cost AS double) ELSE 0 END), 2),
    ROUND(SUM(CAST(line_item_unblended_cost AS double)), 2)
FROM cur_db.hourly_cur
WHERE billing_period = '2026-02'
    AND line_item_line_item_type IN ('Usage', 'EdpDiscount');
```

验证结果（2026-02）：

| category | blended_cost | edp_discount | net_cost |
|----------|-------------|-------------|---------|
| Kiro subscription | $11,512.92 | -$1,439.11 | $10,073.80 |
| Kiro overage (Credits) | $1,133.26 | -$141.66 | $991.60 |
| Q Developer subscription | $4,546.07 | -$568.26 | $3,977.81 |
| Enterprise Support | $1,090.35 | $0.00 | $1,090.35 |
| **TOTAL** | **$19,163.08** | **-$2,259.09** | **$16,903.99** |

---

## 八、参考文档

- Kiro 定价：https://kiro.dev/pricing/
- Kiro Credit 说明：https://kiro.dev/pricing/#what-is-a-credit
- AWS CUR V2 文档：https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html
- Amazon Q Developer 定价：https://aws.amazon.com/q/developer/pricing/

---

> 本文 SQL 已在 AWS 账户 `<your-account-id>` 的 Athena (ap-northeast-2) 上验证。
> 数据来源：CUR V2 `HourlyCUR`，S3 位于 ap-northeast-2。
> 用户映射：Identity Center `<your-identity-store-id>`，N 用户。
