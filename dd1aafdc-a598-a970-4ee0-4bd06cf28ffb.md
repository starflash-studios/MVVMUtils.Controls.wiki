# TagBox.OnTagsChanged Method 
 

Invokes the <a href="d379a1a7-6615-d98a-3659-b6ffe93c6137">TagsChanged</a> event.

**Namespace:**&nbsp;<a href="4f637ccd-63e2-b00f-61ac-3a8f6f805b9b">MVVMUtils.Controls</a><br />**Assembly:**&nbsp;MVVMUtils.Controls (in MVVMUtils.Controls.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public void OnTagsChanged(
	TagBox TB,
	IList<Tag> Tags
)
```

**VB**<br />
``` VB
Public Sub OnTagsChanged ( 
	TB As TagBox,
	Tags As IList(Of Tag)
)
```

**C++**<br />
``` C++
public:
void OnTagsChanged(
	TagBox^ TB, 
	IList<Tag^>^ Tags
)
```

**F#**<br />
``` F#
member OnTagsChanged : 
        TB : TagBox * 
        Tags : IList<Tag> -> unit 

```


#### Parameters
&nbsp;<dl><dt>TB</dt><dd>Type: <a href="d715d974-7694-c9e6-0399-a5d0f870907f">MVVMUtils.Controls.TagBox</a><br />The sender.</dd><dt>Tags</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IList</a>(<a href="deb6a54c-8f30-6003-1d67-fb721049e7a9">Tag</a>)<br />The current collection of tags at the invoked point in time.</dd></dl>

## See Also


#### Reference
<a href="d715d974-7694-c9e6-0399-a5d0f870907f">TagBox Class</a><br /><a href="4f637ccd-63e2-b00f-61ac-3a8f6f805b9b">MVVMUtils.Controls Namespace</a><br />