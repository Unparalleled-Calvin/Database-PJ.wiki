### 项目设计——一卡通系统
#### 表设计

实体集

1. person
    - student
    - teacher
    - others
2. card
3. canteen
4. gate
5. dormitory

联系集

1. card - comsume(cuisine) - canteen
2. card - record - gate
3. card - verification - dorimitory

#### 拓展实现

1. 数据分析可视化   pyecharts绘图
   - 某时刻食堂热力图(查询该时刻前30min的消费记录)
   - 个人菜肴种类偏好报告
2. 防止sql注入 加个保险

#### 近期任务

cch:

- 写文档
- 前端 总版面，可添加组件 细化：食堂点菜、大门

yjj

- 建库
- 所有向表加数据的函数，放在methods/insert.py里