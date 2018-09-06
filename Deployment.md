Do the following steps to deploy on a Linux machine on Amazon AWS. The steps are more or less similar for any Linux machine.

* Build o6: 
  * gradle -PdeployEnv=prod build
* Create a linux image from a amazon linux instance:
* Update java to java 8:
  * sudo yum install java-1.8.0 
  * sudo yum remove java-1.7.0-openjdk
* Generate keys or get those from some provider like Verisign, Comodo, Symantec, etc.:  
  * keytool -genkey -alias tomcat -storetype PKCS12 -keyalg RSA -keysize 2048 -keystore dummyKeystore.p12 -validity 3650
* Install MongoDB

* Create new application.properties, with appropriate vars for:
  * Spring.data.mongodb.uri
  * email.senderPassword
  * Server.ssl.key-store
  * server.port
  * o6.plain-http-port
  * Token keys and secrets, for Captcha as well as payment gateways
  * Change the support password, 
  * Change o6 app url
  * server.ssl.key-store-password

* Import Content metadata to Mongo tables by creating a content metadata xls file and run the ContentMetadataImportScript class, with the correct name of the import file in application.properties.
  * To know format, [see here](https://github.com/opulencesix/Escalate/blob/master/docs/sampleMetadata.xlsx).
* Create text indexes for MongoDB efficiency: db.contentMetadata.createIndex( { "$\*\*": "text" } )
* Start _screen_ (so that session does not terminate on logout) and run:
  * Sudo java -jar <war file> --spring.config.location=<deployment application.properties>
  * Set JVM parameters: XMX (depending upon memory), -Dsun.net.inetaddr.ttl=30. Command: sudo java -jar ../builds/o6-0.0.1-SNAPSHOT.war  --spring.config.location=/home/ec2-user/config/application.properties 

* When the SSL digital certificate for the web application expires, it should be renewed, with the csr as below, and the renewed crt file should be imported into the keystore with the command:
  * keytool -import -alias escalateSymantec -trustcacerts -file ./escalate_sym.crt  -keystore keystore.p12 
  * Password is in the application.properties file. The alias can also be changed. Look at the application.properties file.
