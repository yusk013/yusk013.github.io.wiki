###
使用gulp recreateDb之前，需要以下几个设定：

1. 设置postgresql的环境变量到Path
2. 在运行gulp recreateDb之前，先执行set PGPASSWORD=postgres
3. 这是只能执行第一步，因为第二步以及之后的密码是错的。
4. 再执行set PGPASSWORD=welcome，这时才执行第二步以后的数据库设定


