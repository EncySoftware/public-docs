# <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper"></a> Class ScadIpcRoughnessHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcRoughnessHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcRoughnessHelper](SCADIPC.DotnetHelper.ScadIpcRoughnessHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetAllAround_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetAllAround\(ComWrapper<IScadIpcRoughness\>\)

Native AllAround setting.

```csharp
public static bool GetAllAround(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetAllowance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetAllowance\(ComWrapper<IScadIpcRoughness\>\)

Native Allowance setting.

```csharp
public static string GetAllowance(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetAngle\(ComWrapper<IScadIpcRoughness\>\)

Native angle in radians in the local plane.

```csharp
public static double GetAngle(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetBold\(ComWrapper<IScadIpcRoughness\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetFontFace\(ComWrapper<IScadIpcRoughness\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetFontSize\(ComWrapper<IScadIpcRoughness\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetId\(ComWrapper<IScadIpcRoughness\>\)

Drawing-local identity of this live object.

```csharp
public static long GetId(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetItalic\(ComWrapper<IScadIpcRoughness\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetKind_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetKind\(ComWrapper<IScadIpcRoughness\>\)

Native Kind setting.

```csharp
public static TScadApiRoughnessKind GetKind(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetLay_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetLay\(ComWrapper<IScadIpcRoughness\>\)

Native Lay setting.

```csharp
public static TScadApiRoughnessLay GetLay(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetMethod_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetMethod\(ComWrapper<IScadIpcRoughness\>\)

Native Method setting.

```csharp
public static string GetMethod(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetOtherSide\(ComWrapper<IScadIpcRoughness\>\)

Native opposite-side toggle.

```csharp
public static bool GetOtherSide(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetRequirement1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetRequirement1\(ComWrapper<IScadIpcRoughness\>\)

Native Requirement1 setting.

```csharp
public static string GetRequirement1(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetRequirement2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetRequirement2\(ComWrapper<IScadIpcRoughness\>\)

Native Requirement2 setting.

```csharp
public static string GetRequirement2(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetSourceId\(ComWrapper<IScadIpcRoughness\>\)

Linked native source ID; -1 means detached.

```csharp
public static long GetSourceId(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetX\(ComWrapper<IScadIpcRoughness\>\)

Native X coordinate in local plane model units.

```csharp
public static double GetX(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_GetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__"></a> GetY\(ComWrapper<IScadIpcRoughness\>\)

Native Y coordinate in local plane model units.

```csharp
public static double GetY(this ComWrapper<IScadIpcRoughness> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetAllAround_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Boolean_"></a> SetAllAround\(ComWrapper<IScadIpcRoughness\>, bool\)

Native AllAround setting.

```csharp
public static void SetAllAround(this ComWrapper<IScadIpcRoughness> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetAllowance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_String_"></a> SetAllowance\(ComWrapper<IScadIpcRoughness\>, string\)

Native Allowance setting.

```csharp
public static void SetAllowance(this ComWrapper<IScadIpcRoughness> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Double_"></a> SetAngle\(ComWrapper<IScadIpcRoughness\>, double\)

Native angle in radians in the local plane.

```csharp
public static void SetAngle(this ComWrapper<IScadIpcRoughness> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcRoughness\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcRoughness> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcRoughness\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcRoughness> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcRoughness\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcRoughness> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcRoughness\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcRoughness> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetKind_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__SCADAPI_Model_TScadApiRoughnessKind_"></a> SetKind\(ComWrapper<IScadIpcRoughness\>, TScadApiRoughnessKind\)

Native Kind setting.

```csharp
public static void SetKind(this ComWrapper<IScadIpcRoughness> source, TScadApiRoughnessKind value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetLay_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__SCADAPI_Model_TScadApiRoughnessLay_"></a> SetLay\(ComWrapper<IScadIpcRoughness\>, TScadApiRoughnessLay\)

Native Lay setting.

```csharp
public static void SetLay(this ComWrapper<IScadIpcRoughness> source, TScadApiRoughnessLay value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetMethod_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_String_"></a> SetMethod\(ComWrapper<IScadIpcRoughness\>, string\)

Native Method setting.

```csharp
public static void SetMethod(this ComWrapper<IScadIpcRoughness> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Boolean_"></a> SetOtherSide\(ComWrapper<IScadIpcRoughness\>, bool\)

Native opposite-side toggle.

```csharp
public static void SetOtherSide(this ComWrapper<IScadIpcRoughness> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetRequirement1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_String_"></a> SetRequirement1\(ComWrapper<IScadIpcRoughness\>, string\)

Native Requirement1 setting.

```csharp
public static void SetRequirement1(this ComWrapper<IScadIpcRoughness> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetRequirement2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_String_"></a> SetRequirement2\(ComWrapper<IScadIpcRoughness\>, string\)

Native Requirement2 setting.

```csharp
public static void SetRequirement2(this ComWrapper<IScadIpcRoughness> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Int64_"></a> SetSource\(ComWrapper<IScadIpcRoughness\>, long\)

```csharp
public static void SetSource(this ComWrapper<IScadIpcRoughness> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Double_"></a> SetX\(ComWrapper<IScadIpcRoughness\>, double\)

Native X coordinate in local plane model units.

```csharp
public static void SetX(this ComWrapper<IScadIpcRoughness> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_SetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Double_"></a> SetY\(ComWrapper<IScadIpcRoughness\>, double\)

Native Y coordinate in local plane model units.

```csharp
public static void SetY(this ComWrapper<IScadIpcRoughness> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetAllAround_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAllAround\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static bool TryGetAllAround(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetAllowance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAllowance\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static string TryGetAllowance(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAngle\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static double TryGetAngle(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetId\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static long TryGetId(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetKind_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetKind\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static TScadApiRoughnessKind TryGetKind(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetLay_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLay\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static TScadApiRoughnessLay TryGetLay(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetMethod_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetMethod\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static string TryGetMethod(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetOtherSide\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static bool TryGetOtherSide(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetRequirement1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetRequirement1\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static string TryGetRequirement1(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetRequirement2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetRequirement2\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static string TryGetRequirement2(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSourceId\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static long TryGetSourceId(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetX\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static double TryGetX(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TryGetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetY\(ComWrapper<IScadIpcRoughness\>, out TResultStatus\)

```csharp
public static double TryGetY(this ComWrapper<IScadIpcRoughness> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetAllAround_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAllAround\(ComWrapper<IScadIpcRoughness\>, bool, out TResultStatus\)

```csharp
public static void TrySetAllAround(this ComWrapper<IScadIpcRoughness> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetAllowance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAllowance\(ComWrapper<IScadIpcRoughness\>, string, out TResultStatus\)

```csharp
public static void TrySetAllowance(this ComWrapper<IScadIpcRoughness> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAngle\(ComWrapper<IScadIpcRoughness\>, double, out TResultStatus\)

```csharp
public static void TrySetAngle(this ComWrapper<IScadIpcRoughness> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcRoughness\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcRoughness> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcRoughness\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcRoughness> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcRoughness\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcRoughness> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcRoughness\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcRoughness> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetKind_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__SCADAPI_Model_TScadApiRoughnessKind_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetKind\(ComWrapper<IScadIpcRoughness\>, TScadApiRoughnessKind, out TResultStatus\)

```csharp
public static void TrySetKind(this ComWrapper<IScadIpcRoughness> source, TScadApiRoughnessKind value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetLay_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__SCADAPI_Model_TScadApiRoughnessLay_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLay\(ComWrapper<IScadIpcRoughness\>, TScadApiRoughnessLay, out TResultStatus\)

```csharp
public static void TrySetLay(this ComWrapper<IScadIpcRoughness> source, TScadApiRoughnessLay value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetMethod_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetMethod\(ComWrapper<IScadIpcRoughness\>, string, out TResultStatus\)

```csharp
public static void TrySetMethod(this ComWrapper<IScadIpcRoughness> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetOtherSide\(ComWrapper<IScadIpcRoughness\>, bool, out TResultStatus\)

```csharp
public static void TrySetOtherSide(this ComWrapper<IScadIpcRoughness> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetRequirement1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetRequirement1\(ComWrapper<IScadIpcRoughness\>, string, out TResultStatus\)

```csharp
public static void TrySetRequirement1(this ComWrapper<IScadIpcRoughness> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetRequirement2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetRequirement2\(ComWrapper<IScadIpcRoughness\>, string, out TResultStatus\)

```csharp
public static void TrySetRequirement2(this ComWrapper<IScadIpcRoughness> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSource\(ComWrapper<IScadIpcRoughness\>, long, out TResultStatus\)

```csharp
public static void TrySetSource(this ComWrapper<IScadIpcRoughness> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetX\(ComWrapper<IScadIpcRoughness\>, double, out TResultStatus\)

```csharp
public static void TrySetX(this ComWrapper<IScadIpcRoughness> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessHelper_TrySetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughness__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetY\(ComWrapper<IScadIpcRoughness\>, double, out TResultStatus\)

```csharp
public static void TrySetY(this ComWrapper<IScadIpcRoughness> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

