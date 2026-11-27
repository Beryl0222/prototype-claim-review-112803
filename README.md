# 试制成果证据工作台

业务资料由各方以本地交换文件提交。资料中的组织、人名和事件为合成内容。Python 3.11.2 可直接读取，使用标准库。

## 文本交换

`materials/desk.jsonl` 使用 UTF-8，每行是一条记录。`id` 是本套资料中的唯一编号，`kind` 与 `body` 保留提供者的类别与正文，`refs` 是提供者给出的关联编号，未必已经确认含义或归属。`attrs` 是随正文交来的元数据。输入顺序不代表生效或发生顺序。

原型的 version 为工位登记版本，别称可能重合。试制记录的 run 是单次试制号。验证回执的 slot 为验证席编号，condition 是安排人员申报的工况。visibility 是材料自身的初始可见范围，披露许可记录另有说明的授权。

## 读档

```sh
python3 records.py materials/desk.jsonl
python3 records.py materials/desk.jsonl --record L01
python3 -m unittest discover -s tests -v
```

读档输出资料分布或指定记录的原内容。检查涵盖资料引用、编码保真及交换文件内的编号冲突。
