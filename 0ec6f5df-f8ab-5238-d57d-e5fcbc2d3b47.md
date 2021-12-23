# Out(*T*)&nbsp;Implicit Conversion (Out(*T*) to *T*)
 

Retrieves the current value of the given reference.

**Namespace:**&nbsp;<a href="4f637ccd-63e2-b00f-61ac-3a8f6f805b9b">MVVMUtils.Controls</a><br />**Assembly:**&nbsp;MVVMUtils.Controls (in MVVMUtils.Controls.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static implicit operator T (
	Out<T> O
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	O As Out(Of T)
) As T
```

**C++**<br />
``` C++
static implicit operator T (
	Out<T>^ O
)
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>O</dt><dd>Type: <a href="cb4fe3a6-2237-27ee-6ddc-18e6507fb5e8">MVVMUtils.Controls.Out</a>(<a href="cb4fe3a6-2237-27ee-6ddc-18e6507fb5e8">*T*</a>)<br />The output reference to extract from.</dd></dl>

#### Return Value
Type: <a href="cb4fe3a6-2237-27ee-6ddc-18e6507fb5e8">*T*</a><br />\[Missing <returns> documentation for "M:MVVMUtils.Controls.Out`1.op_Implicit(MVVMUtils.Controls.Out{`0})~`0"\]

## See Also


#### Reference
<a href="cb4fe3a6-2237-27ee-6ddc-18e6507fb5e8">Out(T) Class</a><br /><a href="8884d768-2d04-5057-3bad-311f09914dd4">Implicit Overload</a><br /><a href="4f637ccd-63e2-b00f-61ac-3a8f6f805b9b">MVVMUtils.Controls Namespace</a><br />