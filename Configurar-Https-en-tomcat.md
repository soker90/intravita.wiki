En la carpeta de tomcat, busca la carpeta conf y edita server.xml. Busca algo parecido a esto:

`   <!--
    <Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               clientAuth="false" sslProtocol="TLS" />
    -->`

Y a continuación escribe lo siguiente:

`<Connector SSLEnabled="true" acceptCount="100" clientAuth="false"
    disableUploadTimeout="true" enableLookups="false" maxThreads="25"
    port="8443" keystoreFile="**/rutaproyecto/intravita/keystore.p12**" keystorePass="intravita"
    protocol="org.apache.coyote.http11.Http11NioProtocol" scheme="https"
    secure="true" sslProtocol="TLS" />`

En IntelliJ:
![](http://pix.toile-libre.org/upload/original/1507538148.png)

Guarda y al reiniciar tomcat ya podrás acceder a la aplicación con https mediante la url [https://localhost:8443](https://localhost:8443)