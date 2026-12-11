# <a id="CAMAPI_DotnetHelper_LcsModelItemHelper"></a> Class LcsModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiLcsModelItem](CAMAPI.ModelFormerTypes.ICamApiLcsModelItem.md) — the coordinate system of a model item.
Obtain it via [AsLcs(ComWrapper\<ICamApiModelItem\>)](CAMAPI.DotnetHelper.LcsModelItemHelper.md#CAMAPI_DotnetHelper_LcsModelItemHelper_AsLcs_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__) from an [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md).

```csharp
public static class LcsModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LcsModelItemHelper](CAMAPI.DotnetHelper.LcsModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LcsModelItemHelper_AsLcs_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AsLcs\(ComWrapper<ICamApiModelItem\>\)

QueryInterface on a generic [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md). Non-null only for an item whose type has its own
coordinate system (boxes, cylinders, turn workpiece and others with the CS choice in the item properties);
check <code>.IsNull</code>. Shares the source's RCW - do not use past the source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiLcsModelItem> AsLcs(this ComWrapper<ICamApiModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLcsModelItem](CAMAPI.ModelFormerTypes.ICamApiLcsModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_LcsModelItemHelper_GetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiLcsModelItem__"></a> GetLCS\(ComWrapper<ICamApiLcsModelItem\>\)

Current coordinate system of the item in global coordinates

```csharp
public static TST3DMatrix GetLCS(this ComWrapper<ICamApiLcsModelItem> lcsCom)
```

#### Parameters

`lcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLcsModelItem](CAMAPI.ModelFormerTypes.ICamApiLcsModelItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_LcsModelItemHelper_GetLcsName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiLcsModelItem__"></a> GetLcsName\(ComWrapper<ICamApiLcsModelItem\>\)

Name of the chosen CS: a name from the project CS list, "WConnectorCS" for the workpiece connector,
"GlobalGeomCS" for the global CS of geometry, or "Custom" for a CS set by SetLcsCustom

```csharp
public static string GetLcsName(this ComWrapper<ICamApiLcsModelItem> lcsCom)
```

#### Parameters

`lcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLcsModelItem](CAMAPI.ModelFormerTypes.ICamApiLcsModelItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_LcsModelItemHelper_SetLcsCustom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiLcsModelItem__STTypes_TST3DMatrix_"></a> SetLcsCustom\(ComWrapper<ICamApiLcsModelItem\>, TST3DMatrix\)

Set an arbitrary CS of the item in global coordinates

```csharp
public static void SetLcsCustom(this ComWrapper<ICamApiLcsModelItem> lcsCom, TST3DMatrix matrix)
```

#### Parameters

`lcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLcsModelItem](CAMAPI.ModelFormerTypes.ICamApiLcsModelItem.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_LcsModelItemHelper_SetLcsName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiLcsModelItem__System_String_"></a> SetLcsName\(ComWrapper<ICamApiLcsModelItem\>, string\)

Choose the CS by name: from the project CS list or one of the special names of GetLcsName

```csharp
public static void SetLcsName(this ComWrapper<ICamApiLcsModelItem> lcsCom, string name)
```

#### Parameters

`lcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLcsModelItem](CAMAPI.ModelFormerTypes.ICamApiLcsModelItem.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

