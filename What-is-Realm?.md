A realm is "database" or a collection of usernames and passwords that identify valid users of a web application(or set of web applications). It also list of roles associated with each valid user. We deal with realms in connection with Security requirements in an applications.

When your application has a resource that requires protection and only authorized user has access to it, you needed to integrate authorization feature. Authorization is based on identification and authentication. Identification is a process that enables recognition of an entity by a system, and authentication is a process that verifies the identity of a user, device, or other entity in a computer system, usually as a prerequisite to allowing access to resources in a system[1]. You can setup authorization process completely into your application or you can break down the process so that authentication parts will be handle by your container and authorization part is handled by your application.

A realm, can be stored and used in various way. You can simply stored them in file systems, or any relational databases or  LDAP based directory server or even in memory. If you are using Apache Tomcat as your application server, then it defines a Java interface (org.apache.catalina.Realm) that can be implemented by "plug in" components to establish this connection. Six standard plug-ins are provided, supporting connections to various sources of authentication information: 

* [JDBCRealm](https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html#JDBCRealm) - Accesses authentication information stored in a relational database, accessed via a JDBC driver.
* [DataSourceRealm](https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html#DataSourceRealm) - Accesses authentication information stored in a relational database, accessed via a named JNDI JDBC DataSource.
* [JNDIRealm](https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html#JNDIRealm) - Accesses authentication information stored in an LDAP based directory server, accessed via a JNDI provider.
* [UserDatabaseRealm](https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html#UserDatabaseRealm) - Accesses authentication information stored in an UserDatabase JNDI resource, which is typically backed by an XML document (conf/tomcat-users.xml).
* [MemoryRealm](https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html#MemoryRealm) - Accesses authentication information stored in an in-memory object collection, which is initialized from an XML document (conf/tomcat-users.xml).
* [JAASRealm](https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html#JAASRealm) - Accesses authentication information through the Java Authentication & Authorization Service (JAAS) framework.



[1]: http://docs.oracle.com/javaee/5/tutorial/doc/bnbwk.html#bnbwx "Application Security"
[2]: http://docs.oracle.com/javaee/5/tutorial/doc/bnbxj.html
[3]: https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html#Quick_Start