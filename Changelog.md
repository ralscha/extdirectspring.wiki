## 1.3.0-SNAPSHOT (Scheduled: January 31, 2013)
- New minimal requirements for this release are: Java 1.6, Spring 3.2.0 (from 3.1.x), Jackson 2.1.2 (from 2.0.x) and Servlet 2.4

- [MethodRegistrar](http://jenkins.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/controller/MethodRegistrar.html) now implements the 
[Ordered](http://static.springsource.org/spring/docs/3.2.x/javadoc-api/org/springframework/core/Ordered.html) interface and returns Ordered.LOWEST_PRECEDENCE. This will
put the object at the last position in the event listeners list.

- Support for writing server sent events in a streaming fashion. Add [SSEWriter](http://jenkins.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/controller/SSEWriter.html) as a parameter to the SSE method and write events
with the write method.
```
 @ExtDirectMethod(ExtDirectMethodType.SSE)
 public void sse(SSEWriter sseWriter) {
   SSEvent event = new SSEvent();
   event.set....	    
   sseWriter.write(event);
   //do something else or wait for something or ...
   sseWriter.write(2);
   //...
 }
```
- Add additional [setData](http://jenkins.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/bean/SSEvent.html) method to the class SSEvent that takes an Object as a parameter. The value will be converted to a String by calling the object's toString method.  

- Allowing for @ExtDirectMethod to be part of a meta-annotation. For example:
```
@ExtDirectMethod(value = ExtDirectMethodType.SIMPLE_NAMED, group = "named")
@Target({ ElementType.METHOD })
@Retention(RetentionPolicy.RUNTIME)
public @interface NamedEdsMethod { 
}


@NamedEdsMethod
public String aMethod(String s) {
	...
}
```



----
## [Changelog 1.2.x](Changelog1_2_x)
## [Changelog 1.1.x](Changelog1_1_x)
####[Migration 1.0 -> 1.1](https://github.com/ralscha/extdirectspring/wiki/Migraton1_0_to_1_1)

## [Changelog 1.0.x](Changelog1_0_x)