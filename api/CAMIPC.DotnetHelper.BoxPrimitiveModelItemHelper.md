# <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper"></a> Class BoxPrimitiveModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)

```csharp
public static class BoxPrimitiveModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[BoxPrimitiveModelItemHelper](CAMIPC.DotnetHelper.BoxPrimitiveModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_GetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__"></a> GetLCS\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>\)

Get LCS matrix

```csharp
public static TST3DMatrix GetLCS(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_GetLcsName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__"></a> GetLcsName\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>\)

Name of active CS from project CS list

```csharp
public static string GetLcsName(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__"></a> GetStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>\)

Get uniform stock

```csharp
public static double GetStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_GetXMaxStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__"></a> GetXMaxStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>\)

Get X max stock

```csharp
public static double GetXMaxStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_GetXMinStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__"></a> GetXMinStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>\)

Get X min stock

```csharp
public static double GetXMinStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_GetYMaxStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__"></a> GetYMaxStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>\)

Get Y max stock

```csharp
public static double GetYMaxStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_GetYMinStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__"></a> GetYMinStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>\)

Get Y min stock

```csharp
public static double GetYMinStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_GetZMaxStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__"></a> GetZMaxStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>\)

Get Z max stock

```csharp
public static double GetZMaxStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_GetZMinStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__"></a> GetZMinStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>\)

Get Z min stock

```csharp
public static double GetZMinStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_SetLcsCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__STTypes_TST3DMatrix_"></a> SetLcsCustom\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>, TST3DMatrix\)

Set a custom LCS by matrix

```csharp
public static void SetLcsCustom(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom, TST3DMatrix matrix)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_SetLcsName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__System_String_"></a> SetLcsName\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>, string\)

Select CS by name from project CS list

```csharp
public static void SetLcsName(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom, string name)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>, double\)

Set uniform stock

```csharp
public static void SetStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom, double value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_SetXMaxStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__System_Double_"></a> SetXMaxStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>, double\)

Set X max stock

```csharp
public static void SetXMaxStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom, double value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_SetXMinStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__System_Double_"></a> SetXMinStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>, double\)

Set X min stock

```csharp
public static void SetXMinStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom, double value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_SetYMaxStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__System_Double_"></a> SetYMaxStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>, double\)

Set Y max stock

```csharp
public static void SetYMaxStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom, double value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_SetYMinStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__System_Double_"></a> SetYMinStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>, double\)

Set Y min stock

```csharp
public static void SetYMinStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom, double value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_SetZMaxStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__System_Double_"></a> SetZMaxStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>, double\)

Set Z max stock

```csharp
public static void SetZMaxStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom, double value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BoxPrimitiveModelItemHelper_SetZMinStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem__System_Double_"></a> SetZMinStock\(ComWrapper<ICamIpcBoxPrimitiveModelItem\>, double\)

Set Z min stock

```csharp
public static void SetZMinStock(this ComWrapper<ICamIpcBoxPrimitiveModelItem> boxPrimitiveCom, double value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

