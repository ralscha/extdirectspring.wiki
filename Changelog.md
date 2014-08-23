## 1.4.3-SNAPSHOT (Scheduled: August 31, 2014)
- https://github.com/ralscha/extdirectspring/commit/77fb7c2cf9762d90e556b7ef59abafed43448528
- https://github.com/ralscha/extdirectspring/commit/6c2cc915db2390e55e44581c337fe2c01ebbe9e4
- https://github.com/ralscha/extdirectspring/commit/8dc16a479e91d2fa5f167282423595ca90ff23d7
- https://github.com/ralscha/extdirectspring/commit/5702d87ac0fa591ff4b2feed46d2afaca1540af4


## 1.4.2 - July 20, 2014
- [Issue #128](https://github.com/ralscha/extdirectspring/issues/128)  
Convert MethodInfoCache and ApiCache singleton classes to Spring beans
 
- [Issue #129](https://github.com/ralscha/extdirectspring/issues/129)  
Add support for 'number' in Filter.createFilter

- [Issue #130](https://github.com/ralscha/extdirectspring/issues/130)  
Move getComparison() method to the base Filter class

- [Issue #131](https://github.com/ralscha/extdirectspring/issues/131)  
Support null values in BooleanFilter


## 1.4.1 - March 31, 2014
- [Issue #123](https://github.com/ralscha/extdirectspring/issues/123)
- [Issue #99](https://github.com/ralscha/extdirectspring/issues/99)

## 1.4.0 - December 31, 2013

- [Issue #119](https://github.com/ralscha/extdirectspring/issues/119)   
Extracted the Ext Model Generator and moved the code into it's own project https://github.com/ralscha/extclassgenerator.    
  See also the corresponding issue [Issue #65](https://github.com/ralscha/extdirectspring/issues/65)
  and the [migration guide](https://github.com/ralscha/extclassgenerator/wiki/Migration)

- [Issue #117](https://github.com/ralscha/extdirectspring/issues/117)   
Removed deprecated classes

- [Issue #118](https://github.com/ralscha/extdirectspring/issues/118)  
Minimum requirement for version 1.4.x are Spring 4, Servlet 3 (JEE 6) and Java 6

- [Issue #120](https://github.com/ralscha/extdirectspring/issues/120)   
When the client sends a filter request that only contains a property but no value (`{filter:[{property:"name"}]}`) the library now creates 
a StringFilter instance with a null value. In older versions a null element was added to the filters collection.  

- [Issue #121](https://github.com/ralscha/extdirectspring/issues/121)  
Removed Vary header in the ExtDirectSpringUtils.addCacheHeaders method

- [Issue #122](https://github.com/ralscha/extdirectspring/issues/122)  
Added apiNS, actionNs, remotingApiVar, pollingUrlsVar, sseVar, fullRouterUrl and baseRouterUrl to the [Configuration](http://rasc.ch/eds/apidocs/ch/ralscha/extdirectspring/controller/Configuration.html) class.
