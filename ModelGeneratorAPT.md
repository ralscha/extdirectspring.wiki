**Since 1.3.1**

ExtDirectSpring contains an [APT Processor](http://jenkins.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/generator/ModelAnnotationProcessor.html) 
that is build upon the [ModelGenerator](ModelGenerator). This processor creates Javascript model files during compile time.

In a Maven project add the following configuration into the pom.xml. The [apt-maven-plugin](https://github.com/mysema/maven-apt-plugin) runs by default during the generate-resources phase. 
Calling maven with `mvn generate-resources` on the command line will trigger this phase and creates the source code files if not already created.

```
<plugin>
  <groupId>com.mysema.maven</groupId>
  <artifactId>apt-maven-plugin</artifactId>
  <version>1.0.8</version>
  <executions>					
    <execution>
      <id>modelgen</id>
      <goals>
        <goal>process</goal>
      </goals>
      <configuration>
        <processor>ch.ralscha.extdirectspring.generator.ModelAnnotationProcessor</processor>
        <outputDirectory>src/main/webapp/app</outputDirectory>  
        <options>
           <!-- Add options here. See description below -->
        </options>      
      </configuration>
    </execution>					
  </executions>			
</plugin>
```

The ModelAnnotationProcessor creates one Javascript file for every Java class that is annotated with [@Model](http://jenkins.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/generator/Model.html) 
in the *outputDirectory*. 

**Example**

When the @Model annotation does not contain a value attribute the processor creates the Javascript file directly in the *outputDirectory* and
uses the class name as file name. *src/main/webapp/app/Club.js*
```
@Entity
@Model
public class Club extends AbstractPersistable {
  ...
}
```

When a value attribute exists the processor creates the file and subdirectories based on this value.
The processor ignores the first part of the string (MyApp), names the file with the last part (Team)
and creates subdirectories with all the parts between (model). *src/main/webapp/app/model/Team.js*

```
@Entity
@Model(value = "MyApp.model.Team")
public class Club extends AbstractPersistable {
  ...
}
```

*src/main/webapp/app/model/part/Team.js*
```
@Entity
@Model(value = "MyApp.model.part.Team")
public class Club extends AbstractPersistable {
  ...
}
```


###Options
The ModelAnnotationProcessor supports these options

<table>
  <tr><th>Option</th><th>Description</th></tr>
  <tr>
    <td><code>&lt;debug>true&lt;/debug></code></td>
    <td>Writes the Javascript in a pretty, readable format. <i>DEFAULT</i></td>
  </tr>  
  <tr>
    <td><code>&lt;debug>false&lt;/debug></code></td>
    <td>Writes the Javascript on one line.</td>
  </tr>
  <tr>
    <td><code>&lt;outputFormat>extjs4&lt;/outputFormat></code></td>
    <td>Writes the model class in ExtJs4 format. <i>DEFAULT</i></td>
  </tr>
  <tr>
    <td><code>&lt;outputFormat>touch2&lt;/outputFormat><code></td>
    <td>Writes the model class in Touch2 format.</td>
  </tr>
  <tr>
    <td><code>&lt;includeValidation>none&lt;/includeValidation></code></td>
    <td>Does not include any validation code. <i>DEFAULT</i></td>
  </tr>
  <tr>
    <td><code>&lt;includeValidation>builtin&lt;/includeValidation></code></td>
    <td>Includes validation code but only validations that are built into Ext JS and Sencha Touch.</td>
  </tr>
  <tr>
    <td><code>&lt;includeValidation>all&lt;/includeValidation></code></td>
    <td>Includes all validation code.</td>
  </tr>
  <tr>
    <td><code>&lt;createBaseAndSubclass>true&lt;/createBaseAndSubclass></code> <i>(since 1.3.2)</i></td>
    <td>Creates two files (base and subclass). It does not overwrite the subclass file if it exists.
Example
<pre>
/* ModelBase.js */
Ext.define('MyApp.model.ModelBase', {
extend: 'Ext.data.Model',
fields: [ ... ]
});

/* Model.js */
Ext.define('MyApp.model.Model', {
extend: 'MyApp.model.ModelBase
});
</pre>
</td>
  </tr>
  <tr>
    <td><code>&lt;useSingleQuotes>true&lt;/useSingleQuotes></code> <i>(since 1.3.2)</i></td>
    <td>Writes single quotes instead of double quotes (default)</td>
  </tr>
  <tr>
    <td><code>&lt;surroundApiWithQuotes>true&lt;/surroundApiWithQuotes></code> <i>(since 1.3.2)</i></td>
    <td>Surrounds the values of the proxy/api object with quotes
<pre>
proxy : {
    type : "direct",
    api : {
      read : "userService.read",
      destroy : "userService.destroy"
    }
  }
</pre>
</td>
  </tr>
</table>