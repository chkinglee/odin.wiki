# 2020-05-31
1、elasticsearch搭建与启动
2、springboot集成elasticsearch
Note：在这里没有参照网上的方法添加elasticsearch的依赖，而是利用httpclientUtil写了一个EsUtil，对elasticsearch的读写实际是发起的http请求
3、代码思路
1）需要能够解析配置文件中的自定义配置参数
2）HttpClientUtil、EsUtil，可找到相关开源代码
3）DocController与DocService
4、debug
**Request**
`POST /api/v1/docs/hogwarts/mail/202005310511499702 HTTP/1.1`
`Host: 127.0.0.1:8803`
`Content-Type: application/json`

`{`
	`"id":"202005310511499702",`
	`"createTime": "2020-05-31T05:11:49Z",`
	`"sender":"chkinglee",`
	`"receiver":"lilinzhen9702",`
	`"content":"今天也是充满希望的一天"`
`}`

**Response**
`{`
    `"code": 0,`
    `"message": "success",`
    `"detail": true`
`}`


# 2020-05-30
1、mysql数据库设计
`CREATE TABLE `tenant` (`
  ``id` int(11) NOT NULL AUTO_INCREMENT,`
  ``tenant` varchar(64) DEFAULT NULL COMMENT '业务名',`
  ``module` varchar(64) DEFAULT NULL COMMENT '业务模块',`
  ``indexName` varchar(64) DEFAULT NULL COMMENT '索引',`
  ``typeName` varchar(64) DEFAULT NULL COMMENT '类型',`
  ``description` varchar(64) DEFAULT NULL COMMENT '业务功能描述',`
  `PRIMARY KEY (`id`)`
`) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8`

`mysql> select * from tenant;`
`+----+----------+-------------+---------------------+-------------+-----------------------+`
`| id | tenant   | module      | indexName           | typeName    | description           |`
`+----+----------+-------------+---------------------+-------------+-----------------------+`
`|  1 | mt       | article     | mt_article          | article     | NULL                  |`
`|  2 | hogwarts | mail        | hogwarts_mail       | mail        | 霍格沃茨站内信        |`
`|  3 | hogwarts | application | hgwarts_application | application | 霍格沃茨报名表        |`
`+----+----------+-------------+---------------------+-------------+-----------------------+`
`3 rows in set (0.00 sec)`

2、springboot集成mysql
参考资料
王松 《springboot + vue 全栈开发》

3、springboot集成jpa
参考资料
https://segmentfault.com/a/1190000014269284?utm_source=index-hottest
https://www.jianshu.com/p/2aa3d2dd83bd

4、springboot集成mysql和jpa —— yaml配置
`spring:`
  `datasource:`
    `type: com.alibaba.druid.pool.DruidDataSource`
    `url: jdbc:mysql://127.0.0.1:3306/odin?useUnicode=true&characterEncoding=UTF-8`
    `username: root`
    `password: root`
  `jpa:`
    `hibernate:`
      `naming:`
        `physical-strategy: org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl`

5、代码思路
1）module：Tenant.java
2）repository：TenantRepository.java
3）controller：TenantController.java

6、debug
GET http://127.0.0.1:8803/api/v1/tenant/hogwarts/mail
{
    "code": 0,
    "message": "success",
    "detail": [
        {
            "id": 2,
            "tenant": "hogwarts",
            "module": "mail",
            "indexName": "hogwarts_mail",
            "typeName": "mail"
        }
    ]
}


# 2020-05-29
项目构思
目的：
从0搭建springboot项目，并集成mysql、redis、elasticsearch，作为学习demo
背景：
众多服务都可能有依赖elasticsearch的需求，譬如站内信、文章、文章评论、百科文档、工单等等，将“众多服务”视为“业务方”，则每个业务自行开发针对elasticsearch的功能，不免导致代码开发和维护成本高。可考虑开发一个服务，专心实现对elasticsearch的使用。
需求：
能够根据业务方和业务功能，判断使用业务方规定的索引和类型，处理业务方对elasticsearch的读写请求
设计思路：
1、数据库中记录业务方tenant、业务功能module、对应的索引名称indexName、对应的类型名称typeName。
2、当业务方请求读写文档时，需要携带tenant、module、自定义docId、文档内容的jsonStr。
3、odin根据tenant、module查询数据库，找到对应的indexName和typeName，请求elasticsearch读写
4、考虑性能提升，将数据库中的信息缓存到redis中，odin处理读写请求时先查redis
