# Alert Rules Settings Doc

记录产生prometheus警告的rules设置流程。

### 定义alert rules

首先在yaml格式的文件中定义产生警告的rules，即由PromQL组成的表达式：

```yaml
groups:
- name: host
 rules:
 - alert: high_payment_error
    expr: sum(rate(request_duration_seconds_count{service="front-end",status_code=~"4.+|5.+"}[1m])) * 100 > 1000
    for: 3s
    labels:
      severity: warning
    annotations:
      summary: "error about payment exceeds 1000"
      description: ".........."
```

这里定义了一个前端4.+和5.+错误累计超过1000就报警的rule。

### 引用定义的rules

将此文件命名为alert.rules放在prometheus.yml同级文件夹下，之后在prometheus.yml中添加引用：

```yaml
rule_files:
  - "alert.rules"
```

### 在prometheus中查看

![alert](./images/other/alert.png)

