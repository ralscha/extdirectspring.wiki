## 1.3.0-SNAPSHOT (Scheduled: tbd)
- New minimal requirements for this release are: Java 1.6, Spring 3.2.0 (from 3.1.x), Jackson 2.1.2 (from 2.0.x) and Servlet 2.4
- Support for writing server sent events in a streaming fashion. Add SSEWriter as a parameter to the SSE method and write events
with the write method.
```
 @ExtDirectMethod(ExtDirectMethodType.SSE)
 public void sse(SSEWriter sseWriter) {
   SSEvent event = new SSEvent();
   event.set....	    
   sseWriter.write(event);
   //do something else or wait for something or ...
   sseWriter.write(event);
   //...
 }
```

----
[Changelog version 1.2.x](Changelog1_2_x)
----
[Changelog version 1.1.x](Changelog1_1_x)
----
[Migration 1.0 -> 1.1](https://github.com/ralscha/extdirectspring/wiki/Migraton1_0_to_1_1)
----
[Changelog version 1.0.x](Changelog1_0_x)
----