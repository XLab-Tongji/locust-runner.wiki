# Prometheus Alertmanager Learing Doc

## 1 简介

Prometheus`将数据采集和报警分成了两个模块。通过在 Prometheus 中定义` AlertRule`（告警规则），Prometheus 会周期性的对告警规则进行计算，如果满足告警触发条件就会向 `Alertmanager `发送告警信息。然后我们的`AlertManager`就来管理这些报警信息，包括`silencing`、`inhibition`，聚合报警信息过后通过email、`PagerDuty`、HipChat、Slack 等方式发送消息提示。

`Alertmanager`作为一个独立的组件，负责接收并处理来自Prometheus Server(也可以是其它的客户端程序)的告警信息。`Alertmanager`可以对这些告警信息进行进一步的处理，比如消除重复的告警信息，对告警信息进行分组并且路由到正确的接受方，Prometheus内置了对邮件，Slack等通知方式的支持，同时还支持与`Webhook`的通知集成，以支持更多的可能性。同时`AlertManager`还提供了静默和告警抑制机制来对告警通知行为进行优化。





## 2 特性



#### 2.1 分组

* 可以将详细的告警信息合并成一个通知，避免一次性接受大量的告警通知，而无法对问题进行快速定位
* 通过`Alertmanager`的配置文件进行配置。

#### 2.2 抑制(Inhibition)

* 指当警报发出后，停止重复发送由此警报引发其他错误的警报的机制。(比如网络不可达，导致其他服务连接相关警报)
* 通过`Alertmanager`的配置文件进行配置。

#### 2.3 沉默(Silences)

* Silences是一种简单的特定时间不告警的机制。silences警告是通过匹配器(matchers)来配置，就像路由树一样。传入的警报会匹配RE，如果匹配，将不会为此警报发送通知。

* Web页面进行配置。



## 3 告警规则

Prometheus根据global.evaluation_interval定义的周期计算`PromQL`表达式。如果`PromQL`表达式能够找到匹配的时间序列则会为每一条时间序列产生一个告警实例。

* 允许你基于`PromQL`表达式定义告警触发条件
* 则进行周期性计算，当满足触发条件后则会触发告警通知







### 3.1 Prometheus全局配置文件

* **rule_files**指定一组告警规则文件的访问路径Prometheus启动后会自动扫描这些路径下规则文件中定义的内容，并且根据这些规则计算是否向外部发送通知。
* **global**下的evaluation_interval：计算告警触发条件的周期

修改Prometheus配置文件prometheus.yml，例：

```
rule_files:
- /etc/prometheus/rules/*.rules
```

你可能需要关联Prometheus与Alertmanager：

```
alerting:
  alertmanagers:
    - static_configs:
        targets: ['localhost:9093']
```



### 3.2 告警规则文件

Yaml格式例：

>```
>groups:
>- name: example
>  rules:
>  - alert: HighErrorRate
>    expr: job:request_latency_seconds:mean5m{job="myjob"} > 0.5
>    for: 10m
>    labels:
>      severity: page
>    annotations:
>      summary: High request latency
>      description: description info
>```

**group**:一组相关的规则设置定义

**告警规则**(rule):每一个group中我们可以定义多个告警规则(rule)

#### 3.2.1 告警规则组成

- `alert`：告警规则的名称。

- `expr`：基于PromQL表达式告警触发条件，用于计算是否有时间序列满足该条件。

- `for`：评估等待时间，可选参数。用于表示只有当触发条件持续一段时间后才发送告警。在等待期间新产生告警的状态为pending。

- `labels`：自定义标签，允许用户指定要附加到告警上的一组附加标签。

- `annotations`：用于指定一组附加信息，比如用于描述告警详细信息的文字等。

  使用summary描述告警的概要信息，description用于描述告警的详细信息。同时Alertmanager的UI也会根据这两个标签值，显示告警信息。

##### 3.2.1.1 模板化label和annotations

通过$labels.变量可以访问当前告警实例中指定标签的值。$value则可以获取当前PromQL表达式计算的样本值。

```
# To insert a firing element's label values:
{{ $labels.<labelname> }}
# To insert the numeric expression value of the firing element:
{{ $value }}
```

例：

```
summary: "Instance {{ $labels.instance }} down"

description: "{{ $labels.instance }} of job {{ $labels.job }} has been down for more than 5 minutes."
```





##### 3.2.1.2 告警文件实例

/etc/prometheus/rules/下创建

```
groups:
- name: hostStatsAlert
  rules:
  - alert: hostCpuUsageAlert
    expr: sum(avg without (cpu)(irate(node_cpu{mode!='idle'}[5m]))) by (instance) > 0.85
    for: 1m
    labels:
      severity: page
    annotations:
      summary: "Instance {{ $labels.instance }} CPU usgae high"
      description: "{{ $labels.instance }} CPU usage above 85% (current value: {{ $value }})"
  - alert: hostMemUsageAlert
    expr: (node_memory_MemTotal - node_memory_MemAvailable)/node_memory_MemTotal > 0.85
    for: 1m
    labels:
      severity: page
    annotations:
      summary: "Instance {{ $labels.instance }} MEM usgae high"
      description: "{{ $labels.instance }} MEM usage above 85% (current value: {{ $value }})"
```





## 4 alertmanager.yml

Alertmanager的配置主要包含两个部分：路由(route)以及接收器(receivers)

**路由**(route)：有的告警信息都会从配置中的顶级路由(route)进入路由树，根据路由规则将告警信息发送给相应的接收器。

**接收器**(receivers)：在Alertmanager中可以定义一组接收器，比如可以按照角色(比如系统运维，数据库管理员)来划分多个接收器。接收器可以关联邮件，Slack以及其它方式接收告警信息。

### 4.1 route

路由是一个基于标签匹配的树状匹配结构。根据接收到告警的标签匹配相应的处理方式。

```
[ receiver: <string> ]
[ group_by: '[' <labelname>, ... ']' ]
[ continue: <boolean> | default = false ]

match:
  [ <labelname>: <labelvalue>, ... ]

match_re:
  [ <labelname>: <regex>, ... ]

[ group_wait: <duration> | default = 30s ]

[ group_interval: <duration> | default = 5m ]

[ repeat_interval: <duration> | default = 4h ]

routes:
  [ - <route> ... ]
```

* **route**：首先每一个告警都会从配置文件中顶级的route进入路由树，需要注意的是顶级的route必须匹配所有告警(即不能有任何的匹配设置)，每一个路由都可以定义自己的接受器。告警进入到顶级路由后会遍历所有的子节点。
* **continue**：如果设置了**continue**的值为false，则告警在匹配到第一个子节点之后就直接定制。如果**continue**为true，报警则会继续进行后续子节点的匹配。如果当前告警匹配不到任何的子节点，那么该告警将会基于当前路由节点的接收器配置方式进行处理。
* 告警的匹配有两种方式：
  * 设置**match**规则判断当前告警中是否存在标签labelname并且其值等于labelvalue
  * 通过设置**match_re**验证当前告警标签的值是否满足正则表达式的内容。
* **group_by**：定义分组规则。基于告警中包含的标签，如果满足**group_by**中定义标签名称，那么这些告警将会合并为一个通知发送给接收器。
* **group_wait**：参数设置等待时间，如果在等待时间内当前group接收到了新的告警，这些告警将会合并为一个通知向receiver发送。
* **group_interval**：则用于定义相同的Gourp之间发送告警通知的时间间隔。





### 4.2 Receiver

负责对告警信息进行分组匹配，并将像告警接收器发送通知

```
receivers:
  - <receiver> ...
```

每一个receiver具有一个全局唯一的名称，并且对应一个或者多个通知方式

```
name: <string>
email_configs:
  [ - <email_config>, ... ]
hipchat_configs:
  [ - <hipchat_config>, ... ]
pagerduty_configs:
  [ - <pagerduty_config>, ... ]
pushover_configs:
  [ - <pushover_config>, ... ]
slack_configs:
  [ - <slack_config>, ... ]
opsgenie_configs:
  [ - <opsgenie_config>, ... ]
webhook_configs:
  [ - <webhook_config>, ... ]
victorops_configs:
  [ - <victorops_config>, ... ]
```



#### 4.2.1 自定义模板

认情况下Alertmanager使用了系统自带的默认通知模板，模板源码可以从<https://github.com/prometheus/alertmanager/blob/master/template/default.tmpl>获得。Alertmanager的通知。。Alertmanager也支持用户定义和使用自己的模板，一般来说有两种方式可以选择。

##### 4.2.1.1 模板字符串

用户可以直接在Alertmanager的配置文件中使用模板字符串

```
receivers:
- name: 'slack-notifications'
  slack_configs:
  - channel: '#alerts'
    text: 'https://internal.myorg.net/wiki/alerts/{{ .GroupLabels.app }}/{{ .GroupLabels.alertname }}'
```

##### 4.2.1.2 自定义可复用的模板文件

```
{{ define "slack.myorg.text" }}https://internal.myorg.net/wiki/alerts/{{ .GroupLabels.app }}/{{ .GroupLabels.alertname }}{{ end}}
```

Alertmanager的全局设置中定义templates配置来指定自定义模板的访问路径:

```
# Files from which custom notification template definitions are read.
# The last component may use a wildcard matcher, e.g. 'templates/*.tmpl'.
templates:
  [ - <filepath> ... ]
```

在设置了自定义模板的访问路径后，用户则可以直接在配置中使用该模板

### 

## 5 webhook

自定义的告知方式支持

在Alertmanager中可以使用如下配置定义基于webhook的告警接收器receiver。一个receiver可以对应一组webhook配置。

```yaml
name: 
webhook_configs:
  [ - , ... ]
```

```yaml
# Whether or not to notify about resolved alerts用于指定是否在告警消除时发送回执消息
[ send_resolved:  | default = true ]

# The endpoint to send HTTP POST requests to于接收webhook请求的地址
url: 

# The HTTP client's configuration在需要对请求进行SSL配置时使用。
[ http_config:  | default = global.http_config ]
```



请求的json：

```json
{
  "version": "4",
  "groupKey": <string>,    // key identifying the group of alerts (e.g. to deduplicate)
  "status": "<resolved|firing>",
  "receiver": <string>,
  "groupLabels": <object>,
  "commonLabels": <object>,
  "commonAnnotations": <object>,
  "externalURL": <string>,  // backlink to the Alertmanager.
  "alerts": [
    {
      "labels": <object>,
      "annotations": <object>,
      "startsAt": "<rfc3339>",
      "endsAt": "<rfc3339>"
    }
  ]
}
```





## 6 查看告警状态

* Prometheus WEB界面中的Alerts菜单查看当前Prometheus下的所有告警规则，以及其当前所处的活动状态。

* pending或者firing的告警，Prometheus也会将它们存储到时间序列ALERTS{}中

  ```
  ALERTS{alertname="<alert name>", alertstate="pending|firing", <additional alert labels>}
  ```

  样本值为1：活动状态（pending或者firing）

  样本值为0：从活动状态转换为非活动状态



