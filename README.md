# 上门助浴的双向身份核验与开工归属

社区服务站、核验台和上门派单台的数据交换演练。项目中的人员、组织、地点、编号和业务记录均为合成资料。

## 运行

使用 Python 3.11，仅依赖标准库。

```sh
python3 -m unittest discover -s tests -v
python3 peer_source.py --port 8765
```

在另一个终端查询本机服务。

```sh
curl --fail http://127.0.0.1:8765/records
```

## 本地来源接口

`GET /health` 查询资料服务是否就绪。`GET /records` 给出资料名。
`GET /records/{catalog}` 返回该类资料的 `records` 数组，`GET /records/{catalog}/{id}` 返回单条资料。
时间标记用带时差的 ISO 8601 字符串。同一份业务对象各次变化用新行表示，由各自资料的事件时间和收悉时间区分。空值表示来源未填写或未知，不代表否定。

## 资料口径

核验台分别登记居民本人、授权联系人和上门人员。居民与人员的编号由各自的 issuer 发出，同号不能跨来源相等。staff_roster 记录承接机构和当次可派人员。resident_mandates 的 service_ids、scope 和期限均为已登记事实。
registry_checks 由两处本地认证端产生。subject 是认证得到的主体，device 和 checked_at 描述认证事实。visit_intents 是预约受理端收到的现场确认素材，预约短句是公开展示内容。同一登记端在换设备后仍可认证同一源主体。registry_checks 本身仅记录核验事实。
dispatch_versions 每行都是派单台所见版本，received_at 为传给服务站的时间。状态 planned、cancelled 分别为计划和取消。field_reports 是上门设备补交的记录，dispatch_ref 为设备保存的外部开工凭条，缺失时为 null。dispatch_receipts 是派单台历史对账单，received_at 可晚于 committed_at。

## 合作方回执

`fixtures/operations.json` 给出合作方接收的消息类型与字段。
`POST /partner/{operation}` 还需带调用方的 `message_id`。服务保留收到的消息和对应回执。相同消息编号和内容可重复提交，消息内容不同返回 409。
`GET /partner/{operation}/{message_id}` 查询该合作方是否记录了消息以及它的回执。
部分消息模拟记录后连接异常，`lost_replies` 中的消息在首次提交时返回 503，查询仍能找到真实回执。
合作方回执证明这一方处理了消息，整个业务是否获准由各方各自的数据和承诺决定。此本地服务只在运行期间保留接口接收记录，使用同一合作方进程可连续观察记录。

