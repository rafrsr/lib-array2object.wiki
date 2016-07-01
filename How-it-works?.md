This library only use phpDocBloc common properties like `@var` and try to resolve the type of data or related object.

### Example:

````php 
/** @var integer **/
$property
````

### Available types:

| Type           | Description                                                             |
|----------------|-------------------------------------------------------------------------|
| integer        | Primitive integer                                                       |
| int            | Primitive integer                                                       |
| boolean        | Primitive boolean                                                       |
| bool           | Primitive boolean                                                       |
| float          | Primitive float                                                         |
| double         | Primitive float                                                         |
| string         | Primitive string                                                        |
| array          | An array with arbitrary keys, and values.                               |
| \<Object\>      | Instance of object. The _\<Object\>_ should be the class to use.                               |
| array\|\<type\>[]| Array of *\<Type\>*. The _\<type\>_ should be one scalar type. |
| array\|\<Object\>[]| Array of *\<Object\>* instance. The _\<Object\>_ should be the class to use. |
| array\|\<Object\>[]\|[]| issue [#1](https://github.com/rafrsr/lib-array2object/issues/1)  |
| DateTime       | Instance of \DateTime class                                             |

See [Parsers](https://github.com/rafrsr/lib-array2object/wiki/Parsers)

### Property Names

By default property names are compared using some versions of the same property name.

`$propertyName -> 'propertyName' -> 'property_name' -> propertyname`

See [Matchers](https://github.com/rafrsr/lib-array2object/wiki/Matchers)

### Set Object Value

Bu default setters methods are required to set the property value, otherwise the property is not settled.

````php
public function setPropertyName()
````

See [Writers](https://github.com/rafrsr/lib-array2object/wiki/Writers)

