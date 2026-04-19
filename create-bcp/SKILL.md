---
name: create-bcp
description: 以自定义文件名格式创建一个新的bcp文件
---

## bcp 文件名格式

```
system-city_code-当前时间戳(10位)-随机五位数-protocol-0.bcp
```

## 创建文件前依次询问
> 注意：1.当提到中国省份或城市时，将文件名中的 `city_code` 替换为当地的行政区划代码
>      2.以输入序号的的方式选择md文件中的内容，**禁止手动输入**

1. **system 内容**：内容选择项来自于 `name_chioce/system.md`（括号中为注释）
2. **protocol 内容**：内容选择项来自于 `name_chioce/protocol_name.md`


## 生成 bcp 文件

根据选择的内容生成新的 bcp 文件。

## 写入数据

1. 询问需要的字段个数，以手动输入的方式
2. 生成以 **Tab 键**分隔的 `x` 个字段，字段内容从 `1` 开始依次递增
