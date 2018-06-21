## 查询单个实体
~~~
// 如果查询总数>1会抛异常
        User user = easyJdbcTemplate.selector()
        .SELECT("user_name")
        .FROM("t_user")
        .WHERE("user_name=?")
        .entityClass(User.class)
        .parameters("张三")
        .get();
~~~
  ##      统计条目
~~~
        User user = easyJdbcTemplate.selector()
        .SELECT("user_ame")
        .FROM("t_user")
        .WHERE("user_name=?")
     
        .entityClass(User.class)
        .parameters("张三")
        .count();
~~~
   ##     列表查询
~~~
        List<User> users = easyJdbcTemplate.selector()
        .SELECT("user_name")
        .FROM("t_user")
        .WHERE("u.user_name=?")
        .entityClass(User.class)
        .parameters("张三")
        .list();
~~~
## INNER_JOIN 语句
~~~
 List<User> users = easyJdbcTemplate.selector()
        .SELECT("u.user_name")
        .FROM("t_user   u")
        .INNER_JOIN("t_user1 u1 on u1.uid = u.id")//innerJoin语句
        .WHERE("u.user_name=?")
        .entityClass(User.class)
        .parameters("张三")
        .list();
~~~
   ##     分页查询
~~~
// 查询器
         EasyJdbcSelector jdbcSelector= easyJdbcTemplate.selector()
        .SELECT("user_name")
        .FROM("t_user")
        .WHERE("name=?")
        .WHERE("status=?")
        .parameters("张三");
// 总数
        int count = jdbcSelector.count();
// 列表
        List<User> users = selector
        .entityClass(User.class)
        .startRow(0)
        .limit(20)
        .list();
~~~~