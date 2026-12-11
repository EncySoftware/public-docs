# <a id="SCADAPI_DotnetHelper_ScadLayerStyleHelper"></a> Class ScadLayerStyleHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Live runtime appearance of a layer. Reacquire after drawing reload.

```csharp
public static class ScadLayerStyleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadLayerStyleHelper](SCADAPI.DotnetHelper.ScadLayerStyleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadLayerStyleHelper_GetColor_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLayerStyle__"></a> GetColor\(ComWrapper<IScadApiLayerStyle\>\)

Read the layer color as a Windows COLORREF.

```csharp
public static int GetColor(this ComWrapper<IScadApiLayerStyle> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLayerStyle](SCADAPI.Model.IScadApiLayerStyle.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadLayerStyleHelper_GetLineType_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLayerStyle__"></a> GetLineType\(ComWrapper<IScadApiLayerStyle\>\)

Read the layer line type.

```csharp
public static TScadApiLineType GetLineType(this ComWrapper<IScadApiLayerStyle> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLayerStyle](SCADAPI.Model.IScadApiLayerStyle.md)\>

#### Returns

 [TScadApiLineType](SCADAPI.Model.TScadApiLineType.md)

### <a id="SCADAPI_DotnetHelper_ScadLayerStyleHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLayerStyle__System_Int32_"></a> SetColor\(ComWrapper<IScadApiLayerStyle\>, int\)

Set the layer color without changing its line type.

```csharp
public static void SetColor(this ComWrapper<IScadApiLayerStyle> source, int value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLayerStyle](SCADAPI.Model.IScadApiLayerStyle.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadLayerStyleHelper_SetLineType_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLayerStyle__SCADAPI_Model_TScadApiLineType_"></a> SetLineType\(ComWrapper<IScadApiLayerStyle\>, TScadApiLineType\)

Set the layer line type without changing its color.

```csharp
public static void SetLineType(this ComWrapper<IScadApiLayerStyle> source, TScadApiLineType value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLayerStyle](SCADAPI.Model.IScadApiLayerStyle.md)\>

`value` [TScadApiLineType](SCADAPI.Model.TScadApiLineType.md)

