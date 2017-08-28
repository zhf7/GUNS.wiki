Welcome to the GUNS wiki!
常见问题答疑:

1. 为何有的业务没有service层: 部分业务比较简单,所以就没写service层,写service是为了让复杂业务更有条理,更清晰.  
2. 为何既有dao,又有mapper: mapper是mybatis-plus自动生成的,里边有许多mybatis-plus增强的方法,dao是自己写的业务,mybatis-plus自动生成代码时会覆盖mapper,所以就把自己写的dao分开了,生成代码的时候不影响
3. 为何分页是前端实现:部分页面因为数据量比较少,就直接用客户端分页了,日志页面的分页是采用服务端分页的,如果其他业务有特别需要,可以手动设置一下
4. kaptcha下载不下来,请更新最新代码,最新代码已经把kaptcha的pom换掉了
5. ${ctxPath}这个变量在哪里定义的?这个是beetl自带的具体请看beetl文档
6. Guns v1.0为非spring boot版本,可以跑起来,供大家学习和搭建项目参考用,但是停止维护了,现在只维护spring boot版本!
7. 哪里能配置url拦截器过滤或不过滤某些资源？ 在ShiroConfig类下的shiroFilter方法里配置
8.报session异常的，原因classpath下有spring session的包但是没开spring session的开关，更新下最新代码，然后把yml里边的spring session开关关掉就不报错，如果想开启spring session请看doc目录下的文档
9. 多数据源如何切换?可以参考com.stylefeng.guns.modular.biz.service.impl.TestServiceImpl这个类,通过@DataSource注解可以切换
10. 关于用旧版本开发如何升级到新版本的问题?http://www.cnblogs.com/imbin/p/4498106.html制作增量包