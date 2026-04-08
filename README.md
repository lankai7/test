````md
# 典型值管理组件（typicalvaluewidget）

## 一、组件简介

`typicalvaluewidget` 是一个用于**典型值数据管理**的通用 Qt UI 组件，提供以下能力：

- 多表切换（QComboBox）
- 表格展示（分页 + 勾选）
- 数据筛选（关键字）
- 数据新增 / 删除 / 修改
- 右侧动态详情编辑（基于配置生成）

**设计原则：**

> UI组件只负责展示和交互，不负责数据存储，所有数据操作通过信号通知外部完成。

---

## 二、核心数据结构

### 1. TypicalData（数据模型）

```cpp
struct TypicalData
{
    QString id;                     // 唯一标识（主键，必须唯一）
    QStringList indexData;          // 表格展示数据（按列顺序）

    QMap<QString, QString> detailMap; // 详情数据（key-value）
};
```

#### 说明

| 字段 | 作用 |
|------|------|
| id | 数据唯一标识（删除/修改依赖） |
| indexData | 表格显示内容 |
| detailMap | 右侧详情数据 |

---

### 2. FieldConfig（UI配置）

```cpp
struct FieldConfig
{
    QString key;        // 字段key（绑定控件objectName）
    QString label;      // 显示名称
    QString type;       // 类型：lineEdit / textEdit / spacer
    QString dataType;   // 数据类型：int / double / string
    bool fullRow;       // 是否占整行
};
```

#### 说明

用于通过 JSON 配置动态生成右侧编辑界面。

---

## 三、对外接口

### 1. 设置表列表

```cpp
void setTableList(const QStringList &tableNames);
```

**作用：**
- 初始化表选择下拉框
- 自动触发 `sigTableChanged`

---

### 2. 设置表数据

```cpp
void setTableData(const QString &tableName,
                  const QStringList &headers,
                  const QList<TypicalData> &data);
```

#### 参数说明

| 参数 | 含义 |
|------|------|
| tableName | 当前表名 |
| headers | 表头 |
| data | 数据列表 |

**行为：**
- 刷新表格
- 重置分页
- 更新显示

---

### 3. 获取当前表名

```cpp
QString getCurrentTableName() const;
```

---

## 四、信号说明（业务接口）

### 1. 表切换

```cpp
void sigTableChanged(const QString &tableName);
```

**使用方式：**
- 外部监听
- 加载数据
- 调用 `setTableData`

---

### 2. 删除数据

```cpp
void sigDeleteRequested(const QString &TableName,
                        const QStringList &ids);
```

**说明：**
- 支持跨页选择
- ids 为主键集合

---

### 3. 保存修改

```cpp
void sigSaveRequested(const QString &TableName,
                      const QString &id,
                      const QMap<QString, QString> &data);
```

**说明：**
- data 为右侧编辑后的完整数据

---

### 4. 新增数据

```cpp
void sigAddRequested(const QString &TableName,
                     const TypicalData &data);
```

**说明：**
- id 为空（需外部生成）
- indexData 为表格输入

---

### 5. 另存为

```cpp
void sigSaveAs(const QString &TableName);
```

---

## 五、使用流程（示例）

### 1. 初始化组件

```cpp
typicalvaluewidget *w = new typicalvaluewidget(this);
```

---

### 2. 设置表列表

```cpp
w->setTableList({"变压器", "线路"});
```

---

### 3. 表切换加载数据

```cpp
connect(w, &typicalvaluewidget::sigTableChanged,
        this, [&](const QString &table){

    QList<TypicalData> dataList;
    QStringList headers;

    // TODO: 从数据库或接口加载数据

    w->setTableData(table, headers, dataList);
});
```

---

### 4. 删除数据

```cpp
connect(w, &typicalvaluewidget::sigDeleteRequested,
        this, [&](QString table, QStringList ids){

    // 删除逻辑
});
```

---

### 5. 保存数据

```cpp
connect(w, &typicalvaluewidget::sigSaveRequested,
        this, [&](QString table, QString id, QMap<QString, QString> data){

    // 更新逻辑
});
```

---

### 6. 新增数据

```cpp
connect(w, &typicalvaluewidget::sigAddRequested,
        this, [&](QString table, TypicalData data){

    // 插入逻辑
});
```

---

## 六、筛选功能

### 使用方式

- 输入关键字自动筛选
- 点击“查询”按钮触发

### 规则

- 仅匹配 `indexData[0]`
- 模糊匹配（contains）

---

## 七、分页说明

默认：

```cpp
mPageSize = 20;
```

支持：
- 首页 / 上一页 / 下一页 / 末页
- 手动输入页码

---

## 八、右侧详情编辑

### 数据来源

JSON 配置文件（`table_config.json`）

---

### 支持类型

| type | 控件 |
|------|------|
| lineEdit | 单行输入 |
| textEdit | 多行输入 |
| spacer | 换行 |

---

### 布局规则

#### 普通字段
```
label + input（两列）
```

#### fullRow = true
```
label（1/4） + input（3/4）
```

#### textEdit
```
label 一行
input 一行
```

---

## 九、数据示例

```cpp
TypicalData d;
d.id = "1";
d.indexData = {"变压器A", "220kV"};

d.detailMap["name"] = "变压器A";
d.detailMap["voltage"] = "220";
```

---

## 十、注意事项

### 1. id 必须唯一
否则删除/修改会异常

---

### 2. indexData 必须与 headers 对应

---

### 3. detailMap 的 key 必须匹配配置 key

---

### 4. 新增数据不包含 id
需外部生成后刷新

---

## 十一、推荐架构

```
UI（typicalvaluewidget）
        ↓ 信号
业务层（Controller）
        ↓
数据层（DB / API）
```

---

## 十二、扩展建议

- 支持 ComboBox / 枚举字段
- 支持多列筛选
- 支持服务端分页
- 增加数据校验
- 增加脏数据检测

---

## 十三、总结

该组件适用于：

- 配置管理
- 参数维护
- 多表统一管理

**核心思想：**

> UI负责交互，数据由外部控制
````
