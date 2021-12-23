# ReflectionExtensions.Cast(*TIn*) Method (*TIn*, Type)
 

Forcefully casts the input *Value* to the given runtime <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a>.

**Namespace:**&nbsp;<a href="4f637ccd-63e2-b00f-61ac-3a8f6f805b9b">MVVMUtils.Controls</a><br />**Assembly:**&nbsp;MVVMUtils.Controls (in MVVMUtils.Controls.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static Object? Cast<TIn>(
	this TIn Value,
	Type DesiredType
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Cast(Of TIn) ( 
	Value As TIn,
	DesiredType As Type
) As Object
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename TIn>
static Object^ Cast(
	TIn Value, 
	Type^ DesiredType
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Cast : 
        Value : 'TIn * 
        DesiredType : Type -> Object 

```


#### Parameters
&nbsp;<dl><dt>Value</dt><dd>Type: *TIn*<br />The input value to cast.</dd><dt>DesiredType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />The desired output type.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TIn</dt><dd>The input value type.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a><br />The cast value, or `default`/a null reference (`Nothing` in Visual Basic).

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="d679c43e-93a3-6a9f-a009-7b48f9d5f7ea">ReflectionExtensions Class</a><br /><a href="345ea5da-720f-8116-6427-e4927501e07b">Cast Overload</a><br /><a href="4f637ccd-63e2-b00f-61ac-3a8f6f805b9b">MVVMUtils.Controls Namespace</a><br />