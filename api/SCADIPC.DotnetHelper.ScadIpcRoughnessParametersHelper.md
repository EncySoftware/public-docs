# <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper"></a> Class ScadIpcRoughnessParametersHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcRoughnessParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcRoughnessParametersHelper](SCADIPC.DotnetHelper.ScadIpcRoughnessParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetAllAround_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetAllAround\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native AllAround setting.

```csharp
public static bool GetAllAround(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetAllowance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetAllowance\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native Allowance setting.

```csharp
public static string GetAllowance(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetAngle\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native angle in radians in the local plane.

```csharp
public static double GetAngle(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetBold\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetFontFace\(ComWrapper<IScadIpcRoughnessParameters\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetFontSize\(ComWrapper<IScadIpcRoughnessParameters\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetItalic\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetKind_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetKind\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native Kind setting.

```csharp
public static TScadApiRoughnessKind GetKind(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetLay_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetLay\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native Lay setting.

```csharp
public static TScadApiRoughnessLay GetLay(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetMethod_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetMethod\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native Method setting.

```csharp
public static string GetMethod(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetOtherSide\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native opposite-side toggle.

```csharp
public static bool GetOtherSide(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetRequirement1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetRequirement1\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native Requirement1 setting.

```csharp
public static string GetRequirement1(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetRequirement2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetRequirement2\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native Requirement2 setting.

```csharp
public static string GetRequirement2(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetX\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native X coordinate in local plane model units.

```csharp
public static double GetX(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_GetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> GetY\(ComWrapper<IScadIpcRoughnessParameters\>\)

Native Y coordinate in local plane model units.

```csharp
public static double GetY(this ComWrapper<IScadIpcRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetAllAround_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Boolean_"></a> SetAllAround\(ComWrapper<IScadIpcRoughnessParameters\>, bool\)

Native AllAround setting.

```csharp
public static void SetAllAround(this ComWrapper<IScadIpcRoughnessParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetAllowance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_String_"></a> SetAllowance\(ComWrapper<IScadIpcRoughnessParameters\>, string\)

Native Allowance setting.

```csharp
public static void SetAllowance(this ComWrapper<IScadIpcRoughnessParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Double_"></a> SetAngle\(ComWrapper<IScadIpcRoughnessParameters\>, double\)

Native angle in radians in the local plane.

```csharp
public static void SetAngle(this ComWrapper<IScadIpcRoughnessParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcRoughnessParameters\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcRoughnessParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcRoughnessParameters\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcRoughnessParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcRoughnessParameters\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcRoughnessParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcRoughnessParameters\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcRoughnessParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetKind_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__SCADAPI_Model_TScadApiRoughnessKind_"></a> SetKind\(ComWrapper<IScadIpcRoughnessParameters\>, TScadApiRoughnessKind\)

Native Kind setting.

```csharp
public static void SetKind(this ComWrapper<IScadIpcRoughnessParameters> source, TScadApiRoughnessKind value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetLay_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__SCADAPI_Model_TScadApiRoughnessLay_"></a> SetLay\(ComWrapper<IScadIpcRoughnessParameters\>, TScadApiRoughnessLay\)

Native Lay setting.

```csharp
public static void SetLay(this ComWrapper<IScadIpcRoughnessParameters> source, TScadApiRoughnessLay value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetMethod_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_String_"></a> SetMethod\(ComWrapper<IScadIpcRoughnessParameters\>, string\)

Native Method setting.

```csharp
public static void SetMethod(this ComWrapper<IScadIpcRoughnessParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Boolean_"></a> SetOtherSide\(ComWrapper<IScadIpcRoughnessParameters\>, bool\)

Native opposite-side toggle.

```csharp
public static void SetOtherSide(this ComWrapper<IScadIpcRoughnessParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetRequirement1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_String_"></a> SetRequirement1\(ComWrapper<IScadIpcRoughnessParameters\>, string\)

Native Requirement1 setting.

```csharp
public static void SetRequirement1(this ComWrapper<IScadIpcRoughnessParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetRequirement2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_String_"></a> SetRequirement2\(ComWrapper<IScadIpcRoughnessParameters\>, string\)

Native Requirement2 setting.

```csharp
public static void SetRequirement2(this ComWrapper<IScadIpcRoughnessParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Double_"></a> SetX\(ComWrapper<IScadIpcRoughnessParameters\>, double\)

Native X coordinate in local plane model units.

```csharp
public static void SetX(this ComWrapper<IScadIpcRoughnessParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_SetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Double_"></a> SetY\(ComWrapper<IScadIpcRoughnessParameters\>, double\)

Native Y coordinate in local plane model units.

```csharp
public static void SetY(this ComWrapper<IScadIpcRoughnessParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetAllAround_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAllAround\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static bool TryGetAllAround(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetAllowance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAllowance\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static string TryGetAllowance(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAngle\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static double TryGetAngle(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetKind_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetKind\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static TScadApiRoughnessKind TryGetKind(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetLay_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLay\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static TScadApiRoughnessLay TryGetLay(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetMethod_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetMethod\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static string TryGetMethod(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetOtherSide\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static bool TryGetOtherSide(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetRequirement1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetRequirement1\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static string TryGetRequirement1(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetRequirement2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetRequirement2\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static string TryGetRequirement2(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetX\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static double TryGetX(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TryGetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetY\(ComWrapper<IScadIpcRoughnessParameters\>, out TResultStatus\)

```csharp
public static double TryGetY(this ComWrapper<IScadIpcRoughnessParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetAllAround_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAllAround\(ComWrapper<IScadIpcRoughnessParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetAllAround(this ComWrapper<IScadIpcRoughnessParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetAllowance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAllowance\(ComWrapper<IScadIpcRoughnessParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetAllowance(this ComWrapper<IScadIpcRoughnessParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAngle\(ComWrapper<IScadIpcRoughnessParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetAngle(this ComWrapper<IScadIpcRoughnessParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcRoughnessParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcRoughnessParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcRoughnessParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcRoughnessParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcRoughnessParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcRoughnessParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcRoughnessParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcRoughnessParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetKind_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__SCADAPI_Model_TScadApiRoughnessKind_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetKind\(ComWrapper<IScadIpcRoughnessParameters\>, TScadApiRoughnessKind, out TResultStatus\)

```csharp
public static void TrySetKind(this ComWrapper<IScadIpcRoughnessParameters> source, TScadApiRoughnessKind value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetLay_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__SCADAPI_Model_TScadApiRoughnessLay_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLay\(ComWrapper<IScadIpcRoughnessParameters\>, TScadApiRoughnessLay, out TResultStatus\)

```csharp
public static void TrySetLay(this ComWrapper<IScadIpcRoughnessParameters> source, TScadApiRoughnessLay value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetMethod_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetMethod\(ComWrapper<IScadIpcRoughnessParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetMethod(this ComWrapper<IScadIpcRoughnessParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetOtherSide\(ComWrapper<IScadIpcRoughnessParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetOtherSide(this ComWrapper<IScadIpcRoughnessParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetRequirement1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetRequirement1\(ComWrapper<IScadIpcRoughnessParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetRequirement1(this ComWrapper<IScadIpcRoughnessParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetRequirement2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetRequirement2\(ComWrapper<IScadIpcRoughnessParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetRequirement2(this ComWrapper<IScadIpcRoughnessParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetX\(ComWrapper<IScadIpcRoughnessParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetX(this ComWrapper<IScadIpcRoughnessParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRoughnessParametersHelper_TrySetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetY\(ComWrapper<IScadIpcRoughnessParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetY(this ComWrapper<IScadIpcRoughnessParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

