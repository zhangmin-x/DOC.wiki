#InfluxDB查询语言学习笔记

## 基本的select语句
1. `select * from "h2o_feet"` 表名和字段名要用双引号括起来
2. `select "level description","location","water_level" from "h2o_feet"` select 后面跟的字段名必须要有至少一个field名，只有tag名的话是查询不到东西的
3. `select *::field from "h2o_feet"` 可以查询所有的field字段
4. `select ("water_level" * 2) + 4 from "h2o_feet"` 还可以在查询语句中做一些基本的算术运算，针对field字段
5. `select * from "h2o_feet","h2o_pH"` 可以多个表联查
6. 字段的值要用单引号括起来

## where语句
1. `select * from "h2o_feet" where "water_level" > 8` 支持数值比较符号，> >= = != < <= =~(正则表达式符合) !~(正则表达式不符合)
2. `select * from "h2o_feet" where "level description" = 'below 3 feet'` 字符串的值要用单引号括起来，符号和数值之间要用空格分开
3. `select * from "h2o_feet" where "water_level" + 2 > 11.9` 可以包含简单的数学运算
4. `select "water_level" from "h2o_feet" where "location" <> 'santa_monica' and ("water_level" < -0.59 or "water_level" > 9.95)` tag和field条件可以串联，复杂的一组条件要用括号括起来
5. `select * from "h2o_feet" where time > now() - 7d` 时间戳作为查询条件

## 时间相关语法
1. `select "water_level" from "h2o_feet" where "location" = 'santa_monica' and time >= '2015-08-18T00:00:00.000000000Z' and time <= '2015-08-18T00:12:00Z'` 2015-08-18T00:00:00.000000000Z被称作RFC3339日期格式，ns那里不填写默认为全是0
2. `select "water_level" from "h2o_feet" where "location" = 'santa_monica' and time >= '2015-08-18' and time <= '2015-08-18 00:12:00'` 2015-08-18及2015-08-18 00:12:00被称作类RFC3339日期格式
3. `select "water_level" from "h2o_feet" where "location" = 'santa_monica' and time >= 1439856000000000000 and time <= 1439856720000000000` unix 时间戳绝对范围查询
4. `SELECT "water_level" FROM "h2o_feet" WHERE "location" = 'santa_monica' AND time >= 1439856000s AND time <= 1439856720s` 以秒为单位的时间戳条件查询
5. `SELECT "water_level" FROM "h2o_feet" WHERE time > '2015-09-18T21:24:00Z' + 6m` RFC3339格式时间的运算，m代表分钟
6. `SELECT "water_level" FROM "h2o_feet" WHERE time > 24043524m - 6m` 时间戳的计算
7. `SELECT "level description" FROM "h2o_feet" WHERE time > '2015-09-18T21:18:00Z' AND time < now() + 1000d` 绝对、相对时间混合界定时间范围
8. 在写入数据的时候一定要指定时间戳的时间精度，默认精度为纳秒ns

## group by分句
1. `SELECT MEAN("water_level") FROM "h2o_feet" GROUP BY "location"` group by 要放在where子句后面
2. `SELECT MEAN("index") FROM "h2o_quality" GROUP BY location,randtag` 可以以多个tag分组
3. `SELECT COUNT("water_level") FROM "h2o_feet" WHERE "location"='coyote_creek' AND time >= '2015-08-18T00:00:00Z' AND time <= '2015-08-18T00:30:00Z' GROUP BY time(12m)` 可以按时间区间来对查询结果分组，当前例子以12分钟为一个分隔区间来对结果分组
4. `SELECT COUNT("water_level") FROM "h2o_feet" WHERE time >= '2015-08-18T00:00:00Z' AND time <= '2015-08-18T00:30:00Z' GROUP BY time(12m),"location"` 同时以时间区间和tag来对查询结果分组

## into 分句

## order by 排序
1. `SELECT "water_level" FROM "h2o_feet" WHERE "location" = 'santa_monica' ORDER BY time DESC` 是以时间戳降序排列，用于找到最新的上报数据

## limit和slimit限制结果数量
1. `SELECT "water_level","location" FROM "h2o_feet" LIMIT 3` 限制读取的条数为3条

## offset和soffset分页

## 正则表达式

## 数据类型及数据类型的转换

## 常用运算函数
1. sum()求和
2. max()求最大值
3. mean()求平均值
4. min()求最小值
5. 关于时间的查询，具体时间由php Carbon库生成，然后通过'{}'语法插入到InfluxDB查询语句中