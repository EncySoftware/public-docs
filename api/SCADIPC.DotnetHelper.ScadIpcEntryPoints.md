# <a id="SCADIPC_DotnetHelper_ScadIpcEntryPoints"></a> Class ScadIpcEntryPoints

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

SCADIPC entry points on CAMIPC objects. Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcEntryPoints
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcEntryPoints](SCADIPC.DotnetHelper.ScadIpcEntryPoints.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcEntryPoints_AddScadDrawing_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_String_STTypes_TST3DMatrix_"></a> AddScadDrawing\(ComWrapper<ICamIpcGeometryModel\>, ComWrapper<ICamIpcGeometryTreeNode\>?, string, TST3DMatrix\)

Create a SCAD drawing with one plane under the parent (null means model root); use AsScadModel to edit it.

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> AddScadDrawing(this ComWrapper<ICamIpcGeometryModel> source, ComWrapper<ICamIpcGeometryTreeNode>? parent, string name, TST3DMatrix matrix)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>?

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcEntryPoints_AsScadModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> AsScadModel\(ComWrapper<ICamIpcGeometryTreeNode\>\)

SCAD drawing of the node; a null wrapper for an ordinary node.

```csharp
public static ComWrapper<IScadIpcModel> AsScadModel(this ComWrapper<ICamIpcGeometryTreeNode> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcEntryPoints_GetScadUi_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetScadUi\(ComWrapper<ICamIpcApplication\>\)

SCAD UI services of the application; every call resolves the active project.

```csharp
public static ComWrapper<IScadIpcUi> GetScadUi(this ComWrapper<ICamIpcApplication> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcEntryPoints_TryAddScadDrawing_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_String_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddScadDrawing\(ComWrapper<ICamIpcGeometryModel\>, ComWrapper<ICamIpcGeometryTreeNode\>?, string, TST3DMatrix, out TResultStatus\)

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> TryAddScadDrawing(this ComWrapper<ICamIpcGeometryModel> source, ComWrapper<ICamIpcGeometryTreeNode>? parent, string name, TST3DMatrix matrix, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>?

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcEntryPoints_TryAsScadModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsScadModel\(ComWrapper<ICamIpcGeometryTreeNode\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcModel> TryAsScadModel(this ComWrapper<ICamIpcGeometryTreeNode> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcEntryPoints_TryGetScadUi_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetScadUi\(ComWrapper<ICamIpcApplication\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcUi> TryGetScadUi(this ComWrapper<ICamIpcApplication> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

