<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:p="http://www.springframework.org/schema/p"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:task="http://www.springframework.org/schema/task" xmlns:tx="http://www.springframework.org/schema/tx"
	xmlns:aop="http://www.springframework.org/schema/aop" xmlns:mvc="http://www.springframework.org/schema/mvc"	
	xmlns:jaxrs-client="http://cxf.apache.org/jaxrs-client"
	xsi:schemaLocation="http://www.springframework.org/schema/beans  
                        http://www.springframework.org/schema/beans/spring-beans-3.1.xsd  
                        http://www.springframework.org/schema/context  
                        http://www.springframework.org/schema/context/spring-context-3.1.xsd  
                                http://www.springframework.org/schema/task 
        http://www.springframework.org/schema/task/spring-task-3.0.xsd
           http://www.springframework.org/schema/tx
        http://www.springframework.org/schema/tx/spring-tx-3.0.xsd
           http://www.springframework.org/schema/aop  
    http://www.springframework.org/schema/aop/spring-aop-3.0.xsd 
        http://www.springframework.org/schema/util  
    http://www.springframework.org/schema/util/spring-util-3.0.xsd 
                        http://www.springframework.org/schema/mvc  
                        http://www.springframework.org/schema/mvc/spring-mvc-4.0.xsd
                        http://cxf.apache.org/jaxrs-client http://cxf.apache.org/schemas/jaxrs-client.xsd
                        ">
<!-- 读取数据库配置文件 -->
	<bean id="netcareLiteDbConfig"
		class="com.huawei.netcare.lib.config.util.NetCareConfigurations"
		factory-method="getConfig">
		<constructor-arg>
			<value>deploy_config/netcare_lite_config.properties</value>
		</constructor-arg>
	</bean>

	<bean id="liteDbDataSource" class="org.apache.commons.dbcp2.BasicDataSource">
		<property name="driverClassName">
			<bean id="mysqldb.driver" factory-bean="netcareLiteDbConfig"
				factory-method="getValue">
				<constructor-arg value="mysqldb.driver" />
			</bean>
		</property>
		<property name="url">
			<bean id="litedb.url" factory-bean="netcareLiteDbConfig"
				factory-method="getValue">
				<constructor-arg value="litedb.url" />
			</bean>
		</property>
		<property name="username">
			<bean id="litedb.username" factory-bean="netcareLiteDbConfig"
				factory-method="getValue">
				<constructor-arg value="litedb.username" />
			</bean>
		</property>
		<property name="password">
			<bean id="litedb.password" factory-bean="netcareLiteDbConfig"
				factory-method="getIvDecryptValue">
				<constructor-arg value="litedb.password" />
			</bean>
		</property>
		<property name="maxTotal" value="40" />
		<property name="maxIdle" value="5" />
		
	</bean>

	<!-- 配置sqlSessionFactory -->
	<bean id="commonSqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
		<property name="mapperLocations">
			<array>
				<value>classpath*:mybatis/*/*.xml</value>
				<value>classpath*:sqlMapper/*.xml</value>
			</array>
		</property>
		<property name="dataSource" ref="liteDbDataSource" />
	</bean>

	<!-- 定义SqlSessionTemplate -->
	<bean id="commonSqlSessionTemplate" class="org.mybatis.spring.SqlSessionTemplate">
		<constructor-arg index="0" ref="commonSqlSessionFactory"></constructor-arg>
	</bean>

		<!-- 配置扫描器 -->
	<bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
		<!-- 扫描me.gacl.dao这个包以及它的子包下的所有映射接口类 -->
		<property name="basePackage"
			value="
			com.huawei.netcare.datacenter.homeboardband.mapper,
			com.huawei.netcare.datacenter.homeboardband.homeStorage2Hbase.mapper,
			com.huawei.netcare.lite.dao,com.huawei.netcare.lite.*.dao,
			com.huawei.netcare.lite.dao.*,
			com.huawei.netcare.lite.*.*.dao"></property>
		<property name="sqlSessionFactoryBeanName" value="commonSqlSessionFactory" />
	</bean>

	<tx:annotation-driven transaction-manager="transactionManager" />

	<!-- (事务管理)transaction manager, use JtaTransactionManager for global tx -->
	<bean id="transactionManager"
		class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
		<property name="dataSource" ref="liteDbDataSource" />
	</bean>
	
	<!-- flyway SQL 自动执行类-->
  	<!-- <bean id="flywaySqlMigrationRunner" class="" init-method="initSqlMigration">
 		<property name="dataSource" ref="dataSource"/>
 		<property name="env" >
 			<bean factory-bean="netcareConfig" factory-method="getValue">
 				<constructor-arg value="flyway.deploy.environment"/>
 			</bean>
 		</property>
 		<property name="schemaVersionTable" value="ER_FLYWAY_SV" />
 		<property name="locationsPrefix" value="db/migration" />
 		<property name="exceptionTable" value="ER_FLYWAY_EXCEPTION_LOG" />
 	</bean> -->
</beans>