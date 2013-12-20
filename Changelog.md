## 1.4.0-SNAPSHOT (Scheduled: December 31, 2013)

- Extracted the Ext Model Generator and moved the code into it's own project https://github.com/ralscha/extclassgenerator.    
  See also the corresponding issue [Issue #65](https://github.com/ralscha/extdirectspring/issues/65)

- Removed deprecated classes

- Minimum requirement for version 1.4.x are Spring 4, Servlet 3 (JEE 6) and Java 6

- [Issue #120](https://github.com/ralscha/extdirectspring/issues/120)   
When the client sends a filter request that only contains a property but no value (`{filter:[{property:"name"}]}`) the library now creates 
a StringFilter instance with a null value. In older versions a null element was added to the filters collection.  
