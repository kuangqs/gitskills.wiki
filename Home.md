
[TOC]



**测试环境规范梳理**
===============

#一 目前现状：

## 1 测试环境维护部署流程： 

>***拉取代码-->替换配置文件-->编译打包-->获取编译包-->停测试环境服务-->部署编译包-->启动测试环境服务***

>- 目前基本上整个流程都是由测试在主要驱动；
>- 拉取代码由测试维护；
>- 主要的替换配置文件和编译打包流程由测试维护；
>- 环境部署过程也是由测试维护；


## 2 64打包机器现状： 

>build:线上home、mobile等老服务打包脚本
build_check：对账打包脚本
build_fe：前端打包脚本，老服务，估计已经废弃，需要找王程确认
build_fund：基金打包脚本
build_mc：消息中心打包脚本
build-node-ui：前端node服务打包脚本
build_ucloud：ucloud测试环境home、mobile等老服务打包脚本
build_we_services：新的services打包脚本



## 3 测试环境信息： 

测试环境信息如下：

>- **ucloud:**
uat：ucloud的uat环境
ywcs：ucloud的ywcs环境
xxx：民生又提供了2个商户号，预计测试环境会再增加1～2套
>- **办公网:**
97～100：基金测试环境
102～105：规则引擎测试环境(进行中)
106～109：交易所测试环境
xxx：根据需要新增加的测试环境

更具体信息参见 **测试环境部署.xmind** 文档！



# 二 调整后方案：

## 1 测试环境维护部署流程：

参考运维上线流程：


> ***拉取代码-->替换配置文件-->编译打包-->统一存放编译包-->停测试环境服务-->部署编译包-->启动测试环境服务***

> ***拉取代码-->替换配置文件-->编译打包-->统一存放编译包***

>- 以上流程转交给研发进行维护，研发提供符合对应测试环境可用的部署包并放到统一的存储位置；

> ***统一存放编译包-->停测试环境服务-->部署编译包-->启动测试环境服务***

>- 测试去统一的位置拿编译包，部署到相应的测试环境；



## 2 64打包机器状态：


痛点

>- 代码是由研发开发，应用配置和编译打包本应由研发负责；
>- 研发配置调整不同步，造成出现环境问题无法确认责任人；
>- 目前各项目服务繁多，生产力组维护成本太高，沟通成本巨大；


例子
>- 测试环境与民生交互context明文问题造成测试阻塞2天；
>- redis配置问题造成4.0测试阻塞1天；


**鉴于以上原因打包脚本统一交付给研发负责；**



预期64打包机代码源负责人：
```
build:线上home、mobile等老服务打包脚本    p2p老服务：刘传慧
build_ucloud：测试环境home、mobile等老服务打包脚本p2p老服务:刘传慧
build_check：对账打包脚本				  对账：齐百超
build_fe：前端打包脚本，老服务，估计已经废弃，需要找王程，待确认
build_fund：基金打包脚本                 基金： 刘传东
build_mc：消息中心打包脚本               消息中心： 周寰
build-node-ui：前端node服务打包脚本      前端： 王程
build_we_services：新的services打包脚本     services：武景畔
```

## 3 交付方式

交付方式：
>- 64打包机器的权限8月1日开始运维会统一收回，然后按照各代码源服务负责人授予权限；
>- 中间约定一个月的过渡期，研发和生产力组都有权限，在此期间生产力组同步打包脚本信息给研发，确保研发可对打包脚本进行维护；
>- 待过渡期结束后，运维收回生产力组打包权限，打包脚本完全交由研发维护；


## 5 测试环境信息同步
>- 测试定期同步测试环境的信息到研发、运维、测试，以便相关人员了解测试环境的信息；
>- 测试环境信息包括：zookeeper、redis、DB、nginx、tomcat、node等通用服务；
>- 账号密码相关信息单独同步；



# 三 新增服务接入jenkins规范

## 1 目前jenkins接入服务现状：
 
线上自动打包：
>jenkins访问地址：
>http://172.16.3.85:8080/jenkins/view/Release_online/
>>- **线上：**
0_git_we_services_prod：支付中心打jar包用，提供给其他服务
1_build_fund：基金打包
1_build_prod：主站和移动端等打包
1_build_prod_node：前端打包
1_build_prod_p2p：对账打包
1_build_we_services_prod：交易所、用户中心、支付中心、任务中心打包
Node_production_build_64：（老版）前端打包


ucloud打包和部署：
>jenkins访问地址：
>http://172.16.3.85:8080/jenkins/view/ucloud/
>>- **uat测试环境：**
0_git_we_services_uat：支付中心打jar包用，提供给其他服务
1_build_fund_uat：基金打包
1_build_we_service_uat：交易所、用户中心、支付中心、任务中心打包
1_buildUat_transfer2uat：主站和移动端等打包
1_buildUat_transfer2uat_p2p：对账打包
2_deploy_fund_uat：基金部署
3_deploy2uat：主站和移动端部署
3_deploy2uat_p2p：对账部署
node_1_build_uat：前端打包
node_2_deploy_uat：前端部署

>>- **ywcs环境：**
0_git_we_services_ywcs：支付中心打jar包用，提供给其他服务
1_build_fund_ywcs：基金打包
1_business_build_ywcs：主站和移动端等打包
2_deploy2ywcs：主站和移动端部署
2_deploy_fund_ywcs：基金部署
node_1_build_ywcs：前端打包
node_2_deploy_ywcs：前端部署


办公网打包和部署：
>jenkins访问地址：
>http://172.16.3.85:8080/jenkins/view/web/
>>- **交易所测试环境：**
build_exchange-admin_107
build_home_106
build_mgmt_106
build_mobile_106
QA_Node_pc_deploy_106

>>- **基金测试环境：**
build_api_97_new
build_cms_97_new
build_home_97_new
build_mgmt_97_new
build_mobile_97_new
build_mobile_98_new
build_schedule_98_new
node_1_build_fund
node_2_deploy_fund


## 2 新增服务集成规范： 

>- 基础服务统一由运维进行部署，以下所述服务均为自主开发服务；
>- ucloud测试环境新增服务由研发和生产力组按照下方规范完成；
>- 办公网测试环境新增服务由各项目测试和研发根据实际情况协调；


新增服务打包集成规范：

>- 新增加的服务由研发进行打包；
>- 编译好的包要放到环境统一规划的目录中(线上由运维指定，线下由测试指定)；
>- 研发提供完整的自动化打包脚本并测试通过后，可以集成到jenkins中交由测试进行打包操作；
>- 如自动化打包过程报错，由研发优先查看解决问题；
>- 如研发不能提供自动化打包脚本，则新增服务由研发进行打包操作；

新增服务部署集成规范：
>- 新增服务初次部署由研发按照生产力组规划的主机进行部署；
>- 新增服务部署稳定后，研发同步启停脚本或命令，由生产力组完成自动化部署脚本；
>- 完成自动化部署脚本后可以集成到jenkins中交由测试进行部署操作；
>- 如新部署的编译包不能正常启动，由研发优先查看解决问题；



