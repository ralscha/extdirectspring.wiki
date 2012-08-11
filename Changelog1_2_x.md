## 1.2.1-SNAPSHOT (Scheduled: tbd)

- Responses of **api.js** and **api-debug.js** are now sent with the Content-Type "application/javascript". According to [RFC 4329](http://www.rfc-editor.org/rfc/rfc4329.txt) this is the official type for JavaScript. 
Earlier version of the library sent "application/x-javascript".  
The content-type is configurable with Configuration.setJsContentType(String jsContentType)
```
<bean id="extDirectSpringConfiguration" 
      class="ch.ralscha.extdirectspring.controller.Configuration" 
      p:jsContentType="application/x-javascript"/>
```

- The library now adds HTTP response headers to force caching on the client if request to **api.js** is fingerprinted. These headers are: _Vary_, _Expires_, _ETag_ and _Cache-Control_  
This only happens when the URL is fingerprinted like this example: http://myserver/.../api-1.0.js  
After the word 'api' a hyphen and after that any character follows.  
Examples: api-a.js, api-1.1.1.js, api-ac12e5f914.js, api-20120808101545.js

## 1.2.0 - July 31, 2012

- Push Jackson to version 2.0
- New minimal requirements for this release are: Java 1.6, Spring 3.1.2, Jackson 2.0.5 and Servlet 2.4

  If you stuck on Java 1.5 use version 1.1.x. This release is still supported. 

----
[Changelog for older version 1.1.x](Changelog1_1_x)