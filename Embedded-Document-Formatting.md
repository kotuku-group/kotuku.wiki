This guide describes the formatting that we use to document Kōtuku's class and module functionality.  By following the standard, it is possible to use our tools to not only produce documentation, but the header files that will allow languages to utilise your work.

A benefit of our approach is that you will be able to intersperse documentation throughout your code, targeting the areas where it is needed.  It is not an issue if your code and documentation is split across multiple source files.  The parsing tools can read everything from one folder if necessary.

Documentation can be written for a class-based API or a module-based API.  The tools will not accept a mixture of both in one file, nor can two or more of either type be processed in one session.

The type of documentation that you are writing is determined by the first 'mark', which must be either a `-MODULE-` or `-CLASS-` mark.  This is followed by the API's name and a short description.  The full introduction to the API can then follow as a series of paragraphs.

Here's an example header for the Config class:

```
-CLASS-
Config: Manages the reading and writing of configuration files.

The Config class is provided for reading text based key-values in a simple structured format.

...

-END-
```

The documentation tools will consume as much recognisable paragraph content as possible until the next marker is reached, in this case `-END-`.  Terminating the introduction with an `-END-` marker is recommended so that the parser doesn't consume unintended content.

## Documenting Functions

Standard module interfaces will typically export one or more public functions. Documenting a function is achieved as follows:

```
-FUNCTION-
[name]:   A short description of the function's purpose.
Category: Optional category name
Status:   Can be set to 'Internal' if the function is not to appear in official documentation.

...Long description follows...
```

If a function accepts input, an `-INPUT-` marker is defined that is followed by each parameter in their correct order.  The type of each parameter must be specified with the name.  Here's an example:

```
-INPUT-
double XCoord: Defines horizontal placement.
double YCoord: Defines vertical placement.
```

#### Types

The following table lists the base types that are recognised for declaring input and results:

|Type|C Type|Description|
|:-|:-|:-|
|array(Type)|Type []|An array of `Type`.  _Must_ be followed by `arraysize`.|
|arraysize|int|Specifies the size of the preceding array.|
|buf(Type)|Type *|Pointer to a buffer of `Type`.  _Must_ be followed by a `bufsize` or `structsize` in the next parameter.|
|bufsize|int|Parameter specifies the byte-size of the preceding buffer.|
|char|char|8 bit value.|
|cid|CLASSID|Class UID.|
|cptr|const void *|Pointer to untyped const data.|
|cstr|CSTRING|Pointer to an immutable C-style character string.|
|double|double|64 bit floating point value.|
|eid|EVENTID|Event UID.|
|error|ERROR|Error value.|
|ext|OBJECTPTR|Pointer to an object.|
|fid|FIELD|Field UID|
|flags|int|32 bit int representing bit flags.|
|float|float|32 bit floating point value.|
|func|FUNCTION|Callback function.|
|fptr(Synopsis)|APTR|C function pointer.  The `Synopsis` must start by declaring the result value (which can be void) followed by the input parameters, if any.|
|hhandle|HANDLE|A host-specific resource handle.  Could be an int or pointer, and has meaning to the host operating system only.|
|int|int|32 bit value.|
|int(Ref)|int|32 bit value referring to a named type|
|large|int64_t|64 bit value.|
|maxint|int (32) / int64_t (64)|32 or 64 bit value depending on target CPU.|
|mem|MEMORYID|Memory UID.|
|obj|OBJECTPTR|Pointer to an object.|
|oid|OBJECTID|Object UID.|
|ptr|APTR|Pointer to an untyped data buffer.|
|ptr(Type)|APTR|Pointer to a typed resource, where `Type` is one of those in this table.|
|resource|APTR|Reference to a system resource.|
|short|int16_t|16 bit value.|
|str|STRING|Pointer to a C-style character string.|
|struct(Name)|Name|Reference to a struct identified by Name.|
|struct(*Name)|Name *|A pointer referring to a struct identified by Name.|
|structsize|int|Byte-size of the preceding struct reference.|
|uchar|uint8_t|Unsigned 8 bit value.|
|uint|uint32_t|Unsigned 32 bit value.|
|ushort|uint16_t|Unsigned 16 bit value.|
|void|void|Untyped|

Further to the above, if a typed parameter is a pointer that receives a result, prefix the type with `&`.  For instance, the C type `int *` can be represented as `&int`.  If the result is an allocated resource pointer that can be terminated with `FreeResource()`, use `!` instead of `&`.  This will allow the resource to be terminated by Tiri so that it cannot be leaked.

If a parameter refers to a buffer that will be modified by the function, it must be prefixed with `^` to mark it as mutable.

### Results

If the function returns an `ERR` code, you are expected to list the returnable codes in a `-RESULT-` section as in the following example:

```
-RESULT-
Okay:
AllocMemory:      Reason(s) for memory failure.
InvalidDimension: Reason(s) why dimension values can fail checks.
```

It is not an absolute requirement that a reason is given for each code.  When no reason is specified, a default explanation for that error code will be provided.

In all other cases, the result can be specified in the form of this example with a declaration of the correct type:

```
-RESULT-
int: Description of what the int value represents.
```

## Class Fields

When documenting a class, all fields declared in the class blueprint must be documented.  The template for each field is as follows:

```
-FIELD-
[name]: A short description of the field's purpose.
Lookup: Can refer to a named const type declared in the API's TDL.
Private: If true, the field will not appear in generated documentation.

...Long description follows...
```

## Class Methods and Actions

All methods and actions declared by a class will need to be documented.  The template for both is largely similar, except that actions do not require an `-INPUT-` section:

```
-METHOD|ACTION-
[name]: A short description of the provided functionality.

...Long description follows...

-INPUT-
type Name: Description of input value.
...

-RESULT-
ErrorCode: Optional description of error code.
...
```

## Markup Features

There are a number of markup features available when writing long descriptions, and these can be used to enhance the experience for the reader.  This section documents these features in detail.

### Links

#### Referencing Classes

Use `@ClassName` to refer to another class.  For example, `@VectorRectangle` will generate the word `VectorRectangle` and provide a hyperlink that takes the user directly to the class document.  Indexing is possible by appending a `.` suffix with the name of a supported field, action or method.  For instance, `@VectorRectangle.RX` or `@VectorRectangle.Init()`.

#### Local References

The `#` symbol can be used to link to attributes of a class.  For instance, a class can refer to refer to its own actions and methods with `#Name()`, e.g. `#Activate()`.
References to fields can be achieved with `#FieldName`, e.g. `#Src`.

#### Function References

The `~` symbol is used to link to the functions exported by a module.  E.g. `~AllocMemory()`.
When documenting a class, or when a module needs to reference the function of another, use the format `~ModuleName.Function()` ,
e.g. `~Core.AllocMemory()`.

### Constant References

Use `&Name` to link to constants and struct definitions declared in the module's TDL file.

There is a special usage in which `&Name` can be declared on a single line with no other content. This results in the entire definition being pulled into the document and represented in a table.

### Backticks

Embedded backticks are supported for writing text with a monotype font.  This is suitable for declaring code, constants, numeric values and so forth.

### Code

To write multiple lines of preformatted code, use `<pre>` on one line, follow this with the code, then end with `</pre>` on its own line.

### Headings

Headings can be written inside a `<header>` tag on a single line, e.g. `<header>Technical Notes</header>`

### Lookup Injection

To insert tabulated documentation for a registered struct, enum or flag, use the `!` character followed by the name of the type, for example `!AudioLoop`, `!LOOP` or `!LTYPE`.  The parser expects this feature to be invoked on a single line, on which the reference is the only token.

### Lists

Ordered lists can be written by starting a line with `<list type="ordered">`, followed by a series of `<li>` tags, one per line.  For example:

```
<list type="ordered">
<li>The new owner's class will receive notification via the #NewChild() action.  If the owner rejects the object by sending back an error, SetOwner() will fail immediately.</li>
<li>The object's class will then receive notification via the #NewOwner() action.</li>
<li>The resource tracking of the new owner will be modified so that the object is accepted as its child.  This means that if and when the owning object is destroyed, the new child object will be destroyed with it.</li>
</list>
```

Bullet points can be invoked if the list `type` is set to `bullet`.

---

# Document Processing Tools

The primary tool that we use to produce user documentation is bundled with Kōtuku as `idl-doc.tiri` and can be found in the `scripts\dev\idl\` folder.

Despite it being written as a script, idl-doc is not a stand-alone tool and is instead implemented as an extension of `idl-c.tiri`.  This is because the generation of fully accurate documentation requires inspection of the module's TDL file, as well as the compiled code.

For generating your documentation, please refer to both idl-c and the TDL Reference Manual.
