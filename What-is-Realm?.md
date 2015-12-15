A realm is "database" or a collection of usernames and passwords that identify valid users of a web application(or set of web applications). It also list of roles associated with each valid user. We deal with realms in connection with Security requirements in an applications. 

A realm, can be stored and used in various way. You can simply stored them in file systems, or 

When your application has a resource that requires protection and only authorized user has access to it, you needed to integrate authorization feature. Authorization is based on identification and authentication. Identification is a process that enables recognition of an entity by a system, and authentication is a process that verifies the identity of a user, device, or other entity in a computer system, usually as a prerequisite to allowing access to resources in a system[1]. You can setup authorization process completely into your application or you can break down the process so that authentication parts will be handle by your container and authorization part is handled by your application.

A realm 







[1]: http://docs.oracle.com/javaee/5/tutorial/doc/bnbwk.html#bnbwx "Application Security"
http://docs.oracle.com/javaee/5/tutorial/doc/bnbxj.html
https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html#Quick_Start