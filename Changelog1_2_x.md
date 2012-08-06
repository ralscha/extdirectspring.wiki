## 1.2.1-SNAPSHOT (Scheduled: tbd)

- Responses of api.js and api-debug.js are now sent with the Content-Type "application/javascript".<br/>
  According to [RFC 4329](http://www.rfc-editor.org/rfc/rfc4329.txt) this is the official type for JavaScript.<br/> 
  Earlier version sent "application/x-javascript".<br/>
  The content-type is configurable with Configuration.setJsContentType(String jsContentType)
  
```
         <bean id="extDirectSpringConfiguration" 
          class="ch.ralscha.extdirectspring.controller.Configuration" 
          p:jsContentType="application/x-javascript"/>
```  

## 1.2.0 - July 31, 2012

- Push Jackson to version 2.0
- New minimal requirements for this release are: Java 1.6, Spring 3.1.2, Jackson 2.0.5 and Servlet 2.4

  If you stuck on Java 1.5 use version 1.1.x. This release is still supported. 

----
[Changelog for older version 1.1.x](Changelog1_1_x)