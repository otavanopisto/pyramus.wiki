# Quick start guide for developing Pyramus with Eclipse + JBoss

## Eclipse

- Download and extract Eclipse (http://www.eclipse.org/downloads/)
- Start Eclipse
- Install following items from Eclipse Market place
- Jboss tools



## Git

Install git
--configure git with the following commands

-git config --global user.name "your name"


-git config --global user.email user@email.com

clone  pyramus project from github repository to your working git pyramus directory

git clone https://github.com/otavanopisto/pyramus.git 

(this copies the master-branch to your working directory, the branch may change in case there are changes being made to branching of pyramus)


## Projects

- Import Pyramus project into workspace
-import existing maven project --click advanced options and add name template
pyramus - [artifactId]-[version]     

(helps you to organise projects in eclipse workspace)


## Database

- Get MySQL server up and running.
- Make sure MySQL uses InnoDB as default
- Login to MySQL as root
- Create new database with name of your choosing
- In example we use pyramus.
- Encoding should be utf8 (create database pyramus default charset utf8)
- Download Xmldb-updater from (http://code.google.com/p/java-xmldb-updater/downloads/list)
- Extract Xmldb-updater somewhere in your computer
- Download MySQL Connector (http://dev.mysql.com/downloads/connector/j/)
- Extract mysql-connector-java-x.x.x-bin.jar from connector zip and copy it to xml-db-updater/drivers folder
- Rename preferences.sample as preferences.properties in xml-db-updater folder
- Edit preferences.properties -file with text editor and set: updates.folder to match your pyramus updates folder (e.g. /eclipse/workspace/Pyramus/updates) and update database settings to match your configuration.
- Start updater and run suggested updates.

## JBoss

- Download and extract JBoss (http://www.jboss.org/jbossas/downloads/)
- Navigate to JBoss/bin folder in console (or command prompt in windows)
- Run ./add-user.sh (or add-user.bat in windows) and add new Management User to ManagementRealm
- unzip jboss-as-mysql-module-7.1.1.zip -d /installationd_dir/jboss-as-7.1.1.Final/modules/
- edit standalone/configuration/standalone.xml 

Locate "urn:jboss:domain:datasources:1.0" -subsystem. Find drivers inside in and add mysql driver inside that.
<pre>

<driver name="mysql" module="com.mysql.jdbc">
  <driver-class>com.mysql.jdbc.Driver</driver-class>
</driver>

</pre>
Add datasource for Pyramus before drivers -tag.

<pre>

<datasource jta="true" jndi-name="java:/jdbc/pyramus" pool-name="jdbc/pyramus" enabled="true" use-ccm="false">
  <connection-url>jdbc:mysql://localhost:3306/pyramus</connection-url>
  <driver>mysql</driver>
  <security>
    <user-name>user</user-name>
    <password>password</password>
  </security>
  <validation>
    <validate-on-match>false</validate-on-match>
    <background-validation>false</background-validation>
  </validation>
  <statement>
    <share-prepared-statements>false</share-prepared-statements>
  </statement>
</datasource>

</pre>

Locate "urn:jboss:domain:web:1.1"" -subsystem and change enable-welcome-root to false in virtual-server and change alias example.com to match your address.

<virtual-server name="default-host" enable-welcome-root="false">
  <alias name="localhost"/>
  <alias name="test.pyramus.fi"/>
</virtual-server>  

Locate interfaces and change the contents of public interface to <any-address/>

<interface name="public">
  <any-address/>
</interface>  



- Create new keystore into JBoss/standalone/configuration -folder
- keytool -genkey -keysize 2048 -keyalg RSA -keystore jboss.keystore -alias tomcat
- Use your host name as CN (e.g. dev.pyramus.fi)
- Open keystore with Portecle (http://sourceforge.net/projects/portecle/)
- Export tomcat alias in PEM format to hard drive
- Import exported sertificate as trusted back to keystore with name root
- Edit JBoss/standalone/configuration/standalone.xml file
- Locate urn:jboss:domain:web:1.1 -subsystem
- Add redirect-port="8443" attribute into http connector
- Add https connector:
    <connector name="https" protocol="HTTP/1.1" scheme="https" socket-binding="https" secure="true">
      <ssl name="ssl" key-alias="tomcat" password="password" certificate-key-file="../standalone/configuration/jboss.keystore" protocol="TLS" verify-client="false"/>
    </connector>
- Open Eclipse
- Switch to Java EE perspective
- Configure JBoss server to Eclipse (Servers > New Server)
- Start JBoss (Servers > JBoss 7.1 Runtime Server > Start)
- Navigate to http://localhost:8080 with web browser
- Add new datasource from Profile > Connector > Datasources > Add, with name jdbc/pyramus and JNDI name java:/jdbc/pyramus
- Enable new datasource and test that it works (Connection / Test Connection)
- Go to the datasource's Connection tab and set "Use JTA?" to true (alternatively, edit JBoss/standalone/configuration/standalone.xml file and ensure that in the afore-mentioned datasource, the jta attribute is set to true)

## Setup

- Go back to Eclipse and drag Pyramus project into JBoss server
- Wait until project is deployed and navigate to http://localhost:8080/Pyramus/ with your web browser
- If Pyramus loads fine, navigate to https://localhost:8443/Pyramus/system/initialdata.page with your web browser.
- Login in with admin / querty

Happy coding :)