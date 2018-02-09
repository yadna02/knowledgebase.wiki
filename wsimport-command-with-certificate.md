java -classpath C:\jdk160_29\lib\tools.jar -Djavax.net.ssl.trustStore=c:\jdk160_29\.mykeystore com.sun.tools.internal.ws.WsImport https://host:8443/Webservice?wsdl -p com.test -s ./src"


java -classpath C:\jdk160_29\lib\tools.jar -Djavax.net.ssl.trustStore=c:\jdk160_29\.mykeystore com.sun.tools.internal.ws.WsImport https://host:8443/Webservice?wsdl -p com.test -s ./src"

wsimport
-keep -verbose https://localhost:8443/customer-topdown-service/customerServiceEn
dpoint?wsdl  -Djavax.net.ssl.trustStore=../soapclient.jks

java -classpath C:\Program Files\Java\jdk1.7.0_79\lib\tools.jar -Djavax.net.ssl.trustStore=soapclient.jks com.sun.tools.internal.ws.WsImport https://localhost:8443/customer-topdown-service/customerServiceEndpoint?wsdl -s ./src