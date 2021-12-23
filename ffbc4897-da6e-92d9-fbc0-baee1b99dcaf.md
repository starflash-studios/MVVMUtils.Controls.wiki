# Extensions.GetElementsOfType(*TElement*) Method 
 

Retrieves all generated elements of the given type within the specified *ItemsControl*.

**Namespace:**&nbsp;<a href="4f637ccd-63e2-b00f-61ac-3a8f6f805b9b">MVVMUtils.Controls</a><br />**Assembly:**&nbsp;MVVMUtils.Controls (in MVVMUtils.Controls.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TElement> GetElementsOfType<TElement>(
	this ItemsControl ItemsControl
)
where TElement : FrameworkElement

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetElementsOfType(Of TElement As FrameworkElement) ( 
	ItemsControl As ItemsControl
) As IEnumerable(Of TElement)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename TElement>
where TElement : FrameworkElement
static IEnumerable<TElement>^ GetElementsOfType(
	ItemsControl^ ItemsControl
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetElementsOfType : 
        ItemsControl : ItemsControl -> IEnumerable<'TElement>  when 'TElement : FrameworkElement

```


#### Parameters
&nbsp;<dl><dt>ItemsControl</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.windows.controls.itemscontrol" target="_blank" rel="noopener noreferrer">System.Windows.Controls.ItemsControl</a><br />The parent view.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TElement</dt><dd>The type to return.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">IEnumerable</a>(*TElement*)<br />All child controls of type *TElement*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="https://docs.microsoft.com/dotnet/api/system.windows.controls.itemscontrol" target="_blank" rel="noopener noreferrer">ItemsControl</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="9cdca5c7-fbfd-9083-d1c9-837434cf3efb">Extensions Class</a><br /><a href="4f637ccd-63e2-b00f-61ac-3a8f6f805b9b">MVVMUtils.Controls Namespace</a><br />