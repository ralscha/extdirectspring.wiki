**Since 1.2.1**

ExtDirectSpring contains a simple [generator](http://app.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/generator/ModelGenerator.html) that inspects java classes and creates the corresponding Javascript code for [Model](http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Model) objects. The generator is able to create code for Ext JS 4.x and Sencha Touch 2.x.


To add the generator to your application create a @Controller class and use ModelGenerator.writeModel to write the Javascript code into the response.
The important part here is the url in the @RequestMapping annotation. If the application uses Ext.Loader to load classes on demand this has to match the path to the directory where the models are normally stored. 

    @Controller
    public class ModelController {

        @RequestMapping("/app/model/User.js")
        public void user(HttpServletRequest request, HttpServletResponse response) throws IOException {
            ModelGenerator.writeModel(request, response, User.class, OutputFormat.EXTJS4);
            //or for Sencha Touch 2
            //ModelGenerator.writeModel(request, response, User.class, OutputFormat.TOUCH2);
        }
    }

since 1.2.3 the ModelGenerator also works in a simple servlet:

    @WebServlet(urlPatterns = "/app/model/User.js")
    public class SongModelServlet extends HttpServlet {
	    @Override
	    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		  ModelGenerator.writeModel(request, response, User.class, OutputFormat.EXTJS4);
	    }
    }


This code writes the generated Javascript on one line. To make debugging easier writeModel supports a fifth parameter (debug). If true the generator writes the code in pretty format: 
`ModelGenerator.writeModel(request, response, User.class, OutputFormat.EXTJS4, true);`

**Example**

Provided with this class

    package test;

    public class User {
        private Integer id;
        private String firstName;
        private String lastName;
        private String email;
        private String city;
        
        //get and set methods
        //....
}

the generator creates this Ext JS code

    Ext.define('test.User', {
        extend: 'Ext.data.Model',
        fields: [ {
            name: 'id',
            type: 'int'
        }, {
            name: 'firstName',
            type: 'string'
        }, {
            name: 'lastName',
            type: 'string'
        }, {
            name: 'email',
            type: 'string'
        }, {
            name: 'city',
            type: 'string'
        } ]
    });


The fields of the class do not have to be annotated with a special annotation if the datatype is one of the supported datatypes according to the table below.
If a field uses an unsupported datatype (for example: List&lt;Integer&gt; ids) annotate it with a simple @ModelField. This will create a field in the model code with datatype 'auto'.

The generator tries to read all public accessible properties. If a field should not be part of the model code annotate it with [@JsonIgnore](http://fasterxml.github.com/jackson-annotations/javadoc/2.0.2/com/fasterxml/jackson/annotation/JsonIgnore.html).
The annotations [@ModelField](http://app.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/generator/ModelField.html) and 
[@ModelAssociation](http://app.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/generator/ModelAssociation.html) have precedence over @JsonIgnore. A field will appear in the model code
if one of these two annotations is present despite the @JsonIgnore annotation.

As default the generator takes the fully qualified name of the class as the name of the model object and the 
name of the property as the name of the field.

Datatypes are mapped according to this list if not overwritten with the [@ModelField](http://app.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/generator/ModelField.html) annotation (see below)

<table>
<tr><th>Java</th><th>Ext JS/Sencha Touch</th></tr>
<tr><td>Byte</td><td>int</td></tr>
<tr><td>Short</td><td>int</td></tr>
<tr><td>Integer</td><td>int</td></tr>
<tr><td>Long</td><td>int</td></tr>
<tr><td>java.math.BigInteger</td><td>int</td></tr>
<tr><td>byte</td><td>int</td></tr>
<tr><td>short</td><td>int</td></tr>
<tr><td>int</td><td>int</td></tr>
<tr><td>long</td><td>int</td></tr>

<tr><td>Float</td><td>float</td></tr>
<tr><td>Double</td><td>float</td></tr>
<tr><td>java.math.BigDecimal</td><td>float</td></tr>
<tr><td>float</td><td>float</td></tr>
<tr><td>double</td><td>float</td></tr>

<tr><td>String</td><td>string</td></tr>

<tr><td>java.util.Date</td><td>date</td></tr>
<tr><td>java.util.Calendar</td><td>date</td></tr>
<tr><td>java.util.GregorianCalendar</td><td>date</td></tr>
<tr><td>java.sql.Date</td><td>date</td></tr>
<tr><td>java.sql.Timestamp</td><td>date</td></tr>
<tr><td>org.joda.time.DateTime</td><td>date</td></tr>
<tr><td>org.joda.time.LocalDate</td><td>date</td></tr>

<tr><td>Boolean</td><td>boolean</td></tr>
<tr><td>boolean</td><td>boolean</td></tr>
</table>

**Associations (since 1.2.3)**   
The generator is able to generate code for associations. To recognize associations the bean in question needs to have the [@ModelAssociation](http://app.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/generator/ModelAssociation.html) annotation on the 
field that forms the association. 

Based on this class definition:

    public class Book {
        public int id;
        @ModelAssociation(value = ModelAssociationType.HAS_MANY, model = Author.class)
        public List<Author> authors;
    }

The generator creates this Ext JS model:

    Ext.define('Book', {
      extend : 'Ext.data.Model',
      fields : [ {
        name : 'id',
        type : 'int'
      }],
      associations : [ {
        type : 'hasMany',
        model : 'Author',
        associationKey : 'authors',
        foreignKey : 'book_id',
        name : 'authors'
      } ]
    });
 
Description about the [@ModelAssociation](http://app.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/generator/ModelAssociation.html) annotation see below.
 

**Validation (since 1.2.2)**  
The generator is able to add validation configurations. The generator reads the [javax.validation](http://docs.oracle.com/javaee/6/api/javax/validation/constraints/package-summary.html) and 
[Hibernate validator](http://www.hibernate.org/subprojects/validator.html) annotations and creates corresponding validation configurations. 
The above call to ModelGenerator.writeModel does not add any validation configurations. The program has to call the method with an an additional parameter that specifies what 
validations should be generated (IncludeValidation.BUILTIN or IncludeValidation.ALL).


    ModelGenerator.writeModel(request, response, User.class, OutputFormat.EXTJS4, IncludeValidation.BUILTIN, false);
This call only adds validations that are built into Ext JS and Sencha Touch.     

<table>
<tr><th>Java</th><th>Ext JS/Sencha Touch Code</th></tr>
<tr><td>javax.validation.constraints.NotNull</td><td>presence</td></tr>
<tr><td>org.hibernate.validator.constraints.NotEmpty</td><td>presence</td></tr>
<tr><td>javax.validation.constraints.Size</td><td>length</td></tr>
<tr><td>org.hibernate.validator.constraints.Length</td><td>length</td></tr>
<tr><td>javax.validation.constraints.Pattern</td><td>format</td></tr>
<tr><td>org.hibernate.validator.constraints.Email</td><td>email</td></tr>
</table>


    ModelGenerator.writeModel(request, response, User.class, OutputFormat.EXTJS4, IncludeValidation.BUILTIN, false);
This call will all the above and the following additional validations.
These validations are **not** built in Ext JS and Sencha Touch. You have to add the javascript code for this validations if you want to use them. 
Here is an example: https://github.com/ralscha/extdirectspring-demo/blob/master/src/main/webapp/ux-validations.js 

<table>
<tr><th>Java</th><th>Ext JS/Sencha Touch Code</th></tr>
<tr><td>javax.validation.constraints.DecimalMax</td><td>range</td></tr>
<tr><td>javax.validation.constraints.DecimalMin</td><td>range</td></tr>
<tr><td>javax.validation.constraints.Max</td><td>range</td></tr>
<tr><td>javax.validation.constraints.Min</td><td>range</td></tr>
<tr><td>javax.validation.constraints.Digits</td><td>digits</td></tr>
<tr><td>javax.validation.constraints.Future</td><td>future</td></tr>
<tr><td>javax.validation.constraints.Past</td><td>past</td></tr>
<tr><td>org.hibernate.validator.constraints.CreditCardNumber</td><td>creditCardNumber</td></tr>
<tr><td>org.hibernate.validator.constraints.NotBlank</td><td>notBlank</td></tr>
<tr><td>org.hibernate.validator.constraints.Range</td><td>range</td></tr>
</table>

 
 
Part of the generator are the annotations [@ModelField](http://app.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/generator/ModelField.html) and [@Model](http://app.rasc.ch/jenkins/job/ExtDirectSpring/site/apidocs/ch/ralscha/extdirectspring/generator/Model.html). With these two annotations the default behaviour can
be overwritten and additional informations can be specified that are written to the model object source code. 

**@Model**

<table>
<tr><th>Attribute</th><th>Description</th></tr>
<tr><td>value</td><td>"Classname" of the model. See <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Model">Ext.data.Model</a>. If not present full qualified name of the class is used.</td></tr>
<tr><td>idProperty</td><td>Name of the id property. See <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Model-cfg-idProperty">Ext.data.Model#idProperty</a>. If not present default value of 'id' is used.</td></tr>
<tr><td>paging</td><td>Set this to true if the read method returns an instance of ExtDirectStoreResult. This adds reader: { root: 'records' } to the proxy configuration</td></tr>
<tr><td>readMethod</td><td>Specifies the read method. This is a ExtDirect reference in the form action.methodName. See <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.proxy.Direct-cfg-api">Ext.data.proxy.Direct#api</a>. If only the readMethod is specified generator will write property <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.proxy.Direct-cfg-directFn">directFn</a> instead.</td></tr>
<tr><td>createMethod</td><td>Specifies the create method. This is a ExtDirect reference in the form action.methodName. See <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.proxy.Direct-cfg-api">Ext.data.proxy.Direct#api</a>.</td></tr>
<tr><td>updateMethod</td><td>Specifies the update method. This is a ExtDirect reference in the form action.methodName. See <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.proxy.Direct-cfg-api">Ext.data.proxy.Direct#api</a>.</td></tr>
<tr><td>destroyMethod</td><td>Specifies the destroy method. This is a ExtDirect reference in the form action.methodName. See <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.proxy.Direct-cfg-api">Ext.data.proxy.Direct#api</a>.</td></tr>

<tr><td>messageProperty</td><td>(since 1.3.6) Specifies the messageProperty property in the reader config. See <a href="http://docs.sencha.com/extjs/4.2.2/#!/api/Ext.data.reader.Reader-cfg-messageProperty">Ext.data.reader.Reader#messageProperty</a>.</td></tr>

<tr><td>disablePagingParameters</td><td>(since 1.3.8) When set to true the generator sets the paging parameters (pageParam, startParam, limitParam) in the proxy config to undefinded (Ext JS) or false (Touch). Defaults to false</td></tr>


</table>


**@ModelField**
<table>
<tr><th>Attribute</th><th>Description</th></tr>
<tr><td>value</td><td>Name of the field. Property <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Field-cfg-name">name</a>. If not present the name of the property is used.</td></tr>
<tr><td>type</td><td>Type of the field. Property <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Field-cfg-type">type</a>. If not specified the library uses the list above to determine the type.</td></tr>
<tr><td>defaultValue</td><td>Default value. Property <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Field-cfg-defaultValue">defaultValue</a>.</td></tr>
<tr><td>dateFormat</td><td>Specifies the format of date. Property <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Field-cfg-dateFormat">dateFormat</a>. For a list of all supported formats see Sencha Doc: <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.Date">Ext.Date</a>. Will be ignored if the field is not a date field.</td></tr>
<tr><td>useNull</td><td>If true null value is used if the value cannot be parsed. If false default values are used (0 for integer and float, "" for string and false for boolean). Property <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Field-cfg-useNull">useNull</a>.Only used if type of field is int, float, string or boolean.</td></tr>
<tr><td>mapping</td><td>Typical use for a virtual field to extract field data from the model object. Property '<a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Field-cfg-mapping">mapping</a>' in JS.</td></tr>
<tr><td>persist</td><td>Prevent the value of this field to be serialized or written with Ext.data.writer.Writer. Typical use for a virtual field. Property '<a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Field-cfg-persist">persist</a>' in JS.</td></tr>
<tr><td>convert</td><td>Function which coerces string values in raw data into the field's type. Typical use for a virtual field. Property '<a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.Field-cfg-convert">Ext.data.Field.convert</a>' in JS.</td></tr>
</table>


**@ModelAssociation**
<table>
<tr><th>Attribute</th><th>Valid for</th><th>Description</th></tr>
<tr>
  <td>value</td>
  <td>all</td>
  <td>
    Describes the type of the association. ModelAssociationType.HAS_MANY, ModelAssociationType.BELONGS_TO or ModelAssociationType.HAS_ONE.
    <br/>
    Corresponds to the <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.association.HasMany-cfg-type">type</a> config property.
  </td>
</tr>
<tr>
  <td>model</td>
  <td>all</td>
  <td>
    The class of the model that this object is being associated with.
    If not specified the full qualified class name is used.
    <br/>
    Corresponds to the <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.association.Association-cfg-model">model</a> config property. 
  </td>
</tr>
<tr>
  <td>autoLoad</td>
  <td>HAS_MANY</td>
  <td>
    True to automatically load the related store from a remote source when instantiated. Defaults to false.
	<br/>
	Corresponds to the <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.association.HasMany-cfg-autoLoad">autoLoad</a> config property.    
  </td>
</tr>
<tr>
  <td>foreignKey</td>
  <td>all</td>
  <td>
    The name of the foreign key on the associated model that links it to the 
    owner model. If missing the lowercased name of the owner class plus "_id" is used.
    <br/>
	Corresponds to the <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.association.HasMany-cfg-foreignKey">foreignKey</a> config property.    
  </td>
</tr>
<tr>
  <td>name</td>
  <td>HAS_MANY</td>
  <td>
	 The name of the function to create on the owner model to retrieve the
	 child store. If not specified, the name of the field is used.
	 <br/>  
	 Corresponds to the <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.association.HasMany-cfg-name">name</a> config property.	 
  </td>  
</tr>
<tr>
  <td>primaryKey</td>
  <td>all</td>
  <td>
	 The name of the primary key on the associated model. Default is "id".
	 If the associated model is annotated with @Model(idProperty="..") this value is used.
	 <br/>
	 Corresponds to the <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.association.Association-cfg-primaryKey">primaryKey</a> config property.	 
  </td>
</tr>
<tr>
  <td>setterName</td>
  <td>BELONGS_TO, HAS_ONE</td>
  <td>
	 The name of the setter function that will be added to the local model's
	 prototype. Defaults to 'set' + name of the field, e.g. setCategory.
	 <br/>
	 Corresponds to the <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.association.BelongsTo-cfg-setterName">setterName</a> config property.  
  </td>
</tr>
<tr>
  <td>getterName</td>
  <td>BELONGS_TO, HAS_ONE</td>
  <td>
	 The name of the getter function that will be added to the local model's
	 prototype. Defaults to 'get' + name of the field, e.g. getCategory.
	 <br/>
	 Corresponds to the <a href="http://docs.sencha.com/ext-js/4-1/#!/api/Ext.data.association.BelongsTo-cfg-getterName">getterName</a> config property.  
  </td>
</tr>

</table>


**Example**

Java classes

    @Model(value = "MyApp.Bean", idProperty = "myVerySpecialId", 
            paging = true, readMethod = "beanService.read", 
            createMethod = "beanService.create", updateMethod = "beanService.update", 
            destroyMethod = "beanService.destroy")
    public class Bean {

        @ModelField("myVerySpecialId")
        private int id;
    
        private String firstName;

        @NotEmpty
        private String lastName;
    
        @ModelField
        private List<Integer> someIds;

        @ModelField(dateFormat = "c")
        @Past
        private Date dateOfBirth;

        @JsonIgnore
        private String password;
    
        @ModelField
        @JsonIgnore
        @Email
        private String email;

        @ModelField(type = ModelType.STRING, useNull = true)
        private Long something;

        @ModelField(value = "active", defaultValue = "true")
        private boolean flag;

    	@ModelField(persist = true)
    	@DecimalMax("500000")
    	private BigInteger bigValue;

    	@ModelField(mapping = "bigValue", persist = false, convert = "function(v, record) { return (record.raw.bigValue > 1000000);}")
    	private boolean aBooleanVirtual;
	
    	@ModelAssociation(value = ModelAssociationType.HAS_MANY, model = OtherBean.class, autoLoad = true)
    	public List<OtherBean> otherBeans;

		//get/set methods
	}


	@Model(value = "MyApp.OtherBean")
	public class OtherBean {

		private int id;

		private int bean_id;

		@JsonIgnore
		@ModelAssociation(value = ModelAssociationType.BELONGS_TO)
		private Bean bean;
	
	    //get/set methods
	}
	
Sencha Touch 2.x model objects

    Ext.define("MyApp.Bean",
    {
      extend : "Ext.data.Model",
      config : {
        idProperty : "myVerySpecialId",
        fields : [ {
          name : "myVerySpecialId",
          type : "int"
        }, {
          name : "firstName",
          type : "string"
        }, {
          name : "lastName",
          type : "string"
        }, {
          name : "someIds",
          type : "auto"
        }, {
          name : "dateOfBirth",
          type : "date",
          dateFormat : "c"
        }, {
          name : "email",
          type : "string"
        }, {
          name : "something",
          type : "string",
          useNull : true
        }, {
          name : "active",
          type : "boolean",
          defaultValue : true
        }, {
          name : "bigValue",
          type : "int"
        }, {
          name : "aBooleanVirtual",
          type : "boolean",
          mapping : "bigValue",
          persist : false,
          convert : function(v, record) { return (record.raw.bigValue > 1000000);}
        } ],
        associations : [ {
          type : "hasMany",
          model : "MyApp.OtherBean",
          associationKey : "otherBeans",
          foreignKey : "bean_id",
          primaryKey : "myVerySpecialId",
          autoLoad : true,
          name : "otherBeans"
        } ],
        validations : [ {
          type : "presence",
          field : "lastName"
        }, {
          type : "past",
          field : "dateOfBirth"
        }, {
          type : "email",
          field : "email"
        }, {
          type : "range",
          field : "bigValue",
          max : 500000
        } ],
        proxy : {
          type : "direct",
          idParam : "myVerySpecialId",
          api : {
            read : beanService.read,
            create : beanService.create,
            update : beanService.update,
            destroy : beanService.destroy
          },
          reader : {
            root : "records"
          }
        }
      }
    });

    Ext.define("MyApp.OtherBean",
    {
      extend : "Ext.data.Model",
      config : {
        fields : [ {
          name : "id",
          type : "int"
        }, {
          name : "bean_id",
          type : "int"
        } ],
        associations : [ {
          type : "belongsTo",
          model : "MyApp.Bean",
          associationKey : "bean",
          foreignKey : "bean_id",
          primaryKey : "myVerySpecialId",
          setterName : "setBean",
          getterName : "getBean"
        } ]
      }
    });
