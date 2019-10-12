**ExtDirectSpring** is a library that connects [Ext JS (3.x,4.x,5.x,6.x)](http://www.sencha.com/products/extjs/) 
and [Sencha Touch 2](http://www.sencha.com/products/touch/) JavaScript applications with 
[Spring 3 MVC](http://www.springsource.org/) back ends. The library implements 
the [Ext.Direct](https://docs.sencha.com/extjs/7.0.0-CE/guides/backend_connectors/direct/specification.html) specification. It supports all 
the features of Ext.Direct, from simple remote calls to form posts with file upload.

To make a server method accessible it needs to be annotated with **@ExtDirectMethod** and it has to be a
member of a Spring managed bean.

```java
    @Service
    public class TestAction {
    
      @ExtDirectMethod
      public long multiply(long num) {
        return num * 8;
      }
    }
```

and then call the method from JavaScript

```javascript
    testAction.multiply(2, function(result) {
      Ext.MessageBox.alert("Result", result);
    });
```