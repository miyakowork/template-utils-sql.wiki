## 此类的方法不需要根据实体类及Annotation来生成sql，普通的使用就可以，即传递相关参数
+ 无条件统计一个表
```java
countAll(String tableName);
```
+ AND条件统计一张表的记录
```java
countAndByColumns(String tableName, String... columns);
```
+ OR条件统计一张表的记录
```java
countOrByColumns(String tableName, String... columns);
```
+ AND条件查询所选择的字段
```java
selectPartByColumnsAnd(String tableName, String[] selectColumns, String... conditionColumns);
```
+  AND条件查询所有字段
```java
selectAllByColumns(String tableName, String... columns);
```
+ 无条件查询所有
```java
selectAll(String tableName);
```
+ 插入所有字段
```java
insertAll(String tableName, int columnCount);
```
+ 插入指定字段
```java
insertColumns(String tableName, String... columns)
```
+ 根据指定列条件更新指定列
```java
updateColumnsByColumnArray(String tableName, String[] updateColumns, String[] conditionColumns);
```
+  根据指定的列条件删除表中的记录
```java
deleteByColumns(String tableName, String... columns);
```

