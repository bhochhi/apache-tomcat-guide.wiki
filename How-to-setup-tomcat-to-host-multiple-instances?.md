###This is the way I found if you want each instances to have its own copy of jvm. Follow the steps:

####Tomcat set-up as multiple service instances for production environment to host webapps
-

1.	Download tomcat 7 zip.
2. 	Extract zip into c:/tomcat folder, say the extracted folder is "tomcat_home"
3. 	create folder "instances"
4. 	create folder "tomcat1(or meaning full name based on what webapp you intend to host here.) inside "instances" folder.
5. 	create following folders inside "tomcat1"
		bin,
		conf,
		logs,
		webapps,
		temp,
		work
6. 	copy "tomcat-juli.jar" from tomcat_home/bin
7. 	copy contains of tomcat_home/conf to instances/tomcat1/conf
8. 	From Commandline, CD to tomcat_home/bin
9.	Open instance/tomcat1/conf/server.xml and change the server and connector ports.
9.	set CATALINA_HOME and CATALINA_BASE as follows
		..\bin:\> set CATALINA_HOME=c:/tomcat/tomcat_home
		..\bin:\> set CATALINA_BASE=c:/tomcat/instances/tomcat1
10. Run following command to install tomcat instance as service
		..\bin:\> service.bat install tomcat1(service name)
11. Dump any web applications you wanted to host on instance tomcat1.
12. Open windows services and run the tomcat1 instance.
13. access the app using browser.



-----------Add/Modify the jvm option for tomcat instances hosted as windows service------------

1. 	From Commandline, CD to tomcat_home/bin
2. 	Run following command
		 ..\bin:/>tomcat7w.exe //ES/<service name>
3.  when dialog box is up, select "java" 
4. 	Append following options inside "java_options" and then click apply
		-Xms512m
		-Xmx1024m
		-XX:MaxPermSize=256m
		-XX:+CMSClassUnloadingEnabled
		-XX:+CMSPermGenSweepingEnabled
		-XX:+HeapDumpOnOutOfMemoryError
		-XX:HeapDumpPath=C:\tomcat\instances\tomcat1
5. Hit Apply and restart tomcat to take an effect.


----HOSTING BRMS into tomcat------
1. Create the tomcat instance for BRMS as mentioned above, name it decision-wb
2. Download the latest brms from redhat portal. 
3. Extract the business-central.war folder from the zip and Dump the into ../instances/decision-wb/webapps as "decision-wb"
4. Add following jvm options for tomcat/instances/decision-wb instance as mentioned above
		-Dorg.guvnor.m2repo.dir=C:\.m2\repository
		-Dorg.uberfire.metadata.index.dir=C:\decision_repo
		-Dorg.uberfire.nio.git.dir=C:\decision_repo
		-Dorg.uberfire.nio.git.ssh.cert.dir=c:\decision_repo
		-Xms512m
		-Xmx2048m
		-XX:MaxPermSize=256m
		-XX:+CMSClassUnloadingEnabled
		-XX:+CMSPermGenSweepingEnabled
		-XX:+HeapDumpOnOutOfMemoryError
		-XX:HeapDumpPath=C:\tomcat\instances\decision-wb
5. Apply and restart the service instance.
6. Access brms with following url:
		http://hostname:port/decision-wb
7. PS: Make sure a machine has Maven, git and JDK installed.

