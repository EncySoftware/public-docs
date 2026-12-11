# <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper"></a> Class ToolCuttingDialogHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md) — the window of the feeds and speeds calculator.
Calls on a window that is already closed throw

```csharp
public static class ToolCuttingDialogHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ToolCuttingDialogHelper](CAMAPI.DotnetHelper.ToolCuttingDialogHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_DestroyForm_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__"></a> DestroyForm\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>\)

Close and free the window

```csharp
public static void DestroyForm(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_Flutes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__"></a> Flutes\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>\)

Number of flutes of the tool in the window

```csharp
public static int Flutes(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_IsMillOp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__"></a> IsMillOp\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>\)

The window calculates a milling operation

```csharp
public static bool IsMillOp(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_SetFlutes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__System_Int32_"></a> SetFlutes\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>, int\)

Number of flutes of the tool in the window

```csharp
public static void SetFlutes(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom, int value)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_SetIsMillOp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__System_Boolean_"></a> SetIsMillOp\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>, bool\)

The window calculates a milling operation

```csharp
public static void SetIsMillOp(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom, bool value)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_SetToolDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__System_Double_"></a> SetToolDiameter\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>, double\)

Diameter of the tool in the window, mm

```csharp
public static void SetToolDiameter(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom, double value)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_SetToolMatTypeCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__System_String_"></a> SetToolMatTypeCode\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>, string\)

ISO code of the tool material in the window, e.g. HC

```csharp
public static void SetToolMatTypeCode(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom, string value)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_ShowForm_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__"></a> ShowForm\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>\)

Show the window modally; returns after the user closes it

```csharp
public static void ShowForm(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_ShowFormNonModal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__"></a> ShowFormNonModal\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>\)

Show the window non-modally and return at once; the window is freed when the user closes it

```csharp
public static void ShowFormNonModal(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_ToolDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__"></a> ToolDiameter\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>\)

Diameter of the tool in the window, mm

```csharp
public static double ToolDiameter(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ToolCuttingDialogHelper_ToolMatTypeCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog__"></a> ToolMatTypeCode\(ComWrapper<ICAMAPI\_ToolCuttingDialog\>\)

ISO code of the tool material in the window, e.g. HC

```csharp
public static string ToolMatTypeCode(this ComWrapper<ICAMAPI_ToolCuttingDialog> dialogCom)
```

#### Parameters

`dialogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

