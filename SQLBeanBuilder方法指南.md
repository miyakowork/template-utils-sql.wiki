## 此类中的方法是要根据实体类本身对象和类中的@SQLTable和@Column注解来生成的
+ 无条件统计实体类对应的表中的记录数
```java
//生成SELECT COUNT(*) FROM xxx类似的
countAll();
```
+ And条件统计一个表的记录数,条件由@SQLColumn中的router属性来组成
```java
//即在上面的哪个方法中加入了and条件
countAndByRouters(int... routers);
```
+ Or条件统计，其余同上一条
```java
countOrByRouters(int... routers);
```
+  AND条件查询所选择的字段
```java
selectPartByRoutersAnd(int[] selectColumnsRouters, int... conditionRouters);
```
+ AND条件查询所有字段
```java
selectAllByRoutersAnd(int... routers);
```
+ 无条件查询所有字段
```java
selectAll();
```
+ 根据主键id查询所有字段
```java
selectAllByPk();
```
+ 根据主键id查询所选字段
```java
selectPartByPk(int... routers);
```
+ 插入指定的routers字段
```java
insertRoutersPk(boolean insertPk, int... routers);
```
+ 插入所有字段
```java
 insertAllPk(boolean insertPk)
```
+ 连同主键一起插入
```java
insertAllWithPk();
```
+ 插入所有字段,除主键外
```java
insertAllWithoutPk();
```
+ 插入指定的字段,连同id一起
```java
insertRoutersWithPk(int... routers);
```
+ 插入指定的字段,除主键外
```java
insertRoutersWithoutPk(int... routers);
```
+ 根据指定的条件routers更新指定的routers列
```java
updateRoutersByRouterArray(int[] updateRouters, int[] conditionRouters);
```
+ 同updateRoutersByRouterArray,参数类型换为不不定式
```java
updateRoutersByRouters(int[] updateRouters, int... conditionRouters);
```
+ 根据主键跟新指定routers列
```java
updateRoutersByPk(int... updateRouters);
```
+  根据主键删除表记录
```java
deleteByPk();
```
+ 根据指定的routers条件删除表中的记录
```java
deleteByRouters(int... routers);
```
