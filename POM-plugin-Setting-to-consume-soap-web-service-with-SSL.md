 <properties>
    <base.dirs>C:/Users/VC1/workspace_multimodule/customer-soap-webservice</base.dirs>
</properties>

  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>3.8.1</version>
      <scope>test</scope>
    </dependency>
    
    <!-- JAX-WS This dependency for METRO framework which is used to develop 
			soap based web service -->
		<dependency>
			<groupId>com.sun.xml.ws</groupId>
			<artifactId>jaxws-rt</artifactId> 
			<version>2.2.8</version>
		</dependency>
		
		 <!-- jax-ws runtime from glassfish Metro - project tango -->
    <dependency>
        <groupId>org.glassfish.metro</groupId>
        <artifactId>webservices-rt</artifactId>
        <version>2.3</version>
    </dependency>
    
  </dependencies>
  <build>
    <finalName>customer-soap-webservice</finalName>
    <plugins>
    	<plugin>
    <groupId>org.jvnet.jax-ws-commons</groupId>
    <artifactId>jaxws-maven-plugin</artifactId>
    <version>2.3</version>
    <executions>
        <execution>
            <phase>generate-sources</phase>
            <goals>
                <goal>wsimport</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <vmArgs>
            <vmArg>-Djavax.net.ssl.trustStore=ssl/soapclient.jks</vmArg>
        </vmArgs>
        <wsdlUrls>
            <wsdlUrl>https://localhost:8443/customer-topdown-service/customerServiceEndpoint?wsdl</wsdlUrl>
        </wsdlUrls>
            <sourceDestDir>${base.dirs}/src/main/java</sourceDestDir>
            <xnocompile>true</xnocompile>
            <verbose>true</verbose>
            <extension>true</extension>
    </configuration>
</plugin>
    </plugins>
  </build>
</project>

http://zoltanaltfatter.com/2016/04/30/soap-over-https-with-client-certificate-authentication/