# <a id="CAMIPC_DotnetHelper_LcsModelItemHelper"></a> Class LcsModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcLcsModelItem](CAMIPC.ModelFormerTypes.ICamIpcLcsModelItem.md) — the coordinate system of a model item.
Obtain it via [AsLcs(ComWrapper\<ICamIpcModelItem\>)](CAMIPC.DotnetHelper.LcsModelItemHelper.md#CAMIPC_DotnetHelper_LcsModelItemHelper_AsLcs_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__) from an [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md). Mirrors ICamApiLcsModelItem.

```csharp
public static class LcsModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LcsModelItemHelper](CAMIPC.DotnetHelper.LcsModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_LcsModelItemHelper_AsLcs_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> AsLcs\(ComWrapper<ICamIpcModelItem\>\)

QueryInterface on a generic [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md). Non-null only for an item whose type has its own
coordinate system (boxes, cylinders, turn workpiece and others with the CS choice in the item properties);
check <code>.IsNull</code>.

```csharp
public static ComWrapper<ICamIpcLcsModelItem> AsLcs(this ComWrapper<ICamIpcModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLcsModelItem](CAMIPC.ModelFormerTypes.ICamIpcLcsModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_LcsModelItemHelper_GetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcLcsModelItem__"></a> GetLCS\(ComWrapper<ICamIpcLcsModelItem\>\)

Current coordinate system of the item in global coordinates

```csharp
public static TST3DMatrix GetLCS(this ComWrapper<ICamIpcLcsModelItem> lcsCom)
```

#### Parameters

`lcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLcsModelItem](CAMIPC.ModelFormerTypes.ICamIpcLcsModelItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_LcsModelItemHelper_GetLcsName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcLcsModelItem__"></a> GetLcsName\(ComWrapper<ICamIpcLcsModelItem\>\)

Name of the chosen CS: a name from the project CS list, "WConnectorCS" for the workpiece connector,
"GlobalGeomCS" for the global CS of geometry, or "Custom" for a CS set by SetLcsCustom

```csharp
public static string GetLcsName(this ComWrapper<ICamIpcLcsModelItem> lcsCom)
```

#### Parameters

`lcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLcsModelItem](CAMIPC.ModelFormerTypes.ICamIpcLcsModelItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_LcsModelItemHelper_SetLcsCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcLcsModelItem__STTypes_TST3DMatrix_"></a> SetLcsCustom\(ComWrapper<ICamIpcLcsModelItem\>, TST3DMatrix\)

Set an arbitrary CS of the item in global coordinates

```csharp
public static void SetLcsCustom(this ComWrapper<ICamIpcLcsModelItem> lcsCom, TST3DMatrix matrix)
```

#### Parameters

`lcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLcsModelItem](CAMIPC.ModelFormerTypes.ICamIpcLcsModelItem.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_LcsModelItemHelper_SetLcsName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcLcsModelItem__System_String_"></a> SetLcsName\(ComWrapper<ICamIpcLcsModelItem\>, string\)

Choose the CS by name: from the project CS list or one of the special names of GetLcsName

```csharp
public static void SetLcsName(this ComWrapper<ICamIpcLcsModelItem> lcsCom, string name)
```

#### Parameters

`lcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLcsModelItem](CAMIPC.ModelFormerTypes.ICamIpcLcsModelItem.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

