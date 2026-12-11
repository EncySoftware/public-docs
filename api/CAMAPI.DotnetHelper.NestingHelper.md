# <a id="CAMAPI_DotnetHelper_NestingHelper"></a> Class NestingHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md) and the nesting entry points of the geometry model

```csharp
public static class NestingHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NestingHelper](CAMAPI.DotnetHelper.NestingHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_NestingHelper_AddSheet_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiNesting__"></a> AddSheet\(ComWrapper<ICamApiNesting\>\)

Add a sheet of the last sheet's size

```csharp
public static ComWrapper<ICamApiNestingSheet> AddSheet(this ComWrapper<ICamApiNesting> nestingCom)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNestingSheet](CAMAPI.GeomModel.ICamApiNestingSheet.md)\>

### <a id="CAMAPI_DotnetHelper_NestingHelper_AsNesting_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> AsNesting\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Nesting of the node; a null wrapper when the node is not a nesting

```csharp
public static ComWrapper<ICamApiNesting> AsNesting(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)\>

### <a id="CAMAPI_DotnetHelper_NestingHelper_CancelRun_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiNesting__"></a> CancelRun\(ComWrapper<ICamApiNesting\>\)

Stop the running run

```csharp
public static void CancelRun(this ComWrapper<ICamApiNesting> nestingCom)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)\>

### <a id="CAMAPI_DotnetHelper_NestingHelper_CreateNesting_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> CreateNesting\(ComWrapper<ICAMAPIGeometryModel\>, ComWrapper<ICAMAPIGeometryTreeNode\>\)

Create a nesting from the curves of the source node and the nodes under it; returns the new nesting node.
The contours the nesting could not read are listed by the nesting's GetIgnoredContour.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> CreateNesting(this ComWrapper<ICAMAPIGeometryModel> modelCom, ComWrapper<ICAMAPIGeometryTreeNode> sourceNodeCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`sourceNodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_NestingHelper_GetIgnoredContour_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiNesting__System_Int32_"></a> GetIgnoredContour\(ComWrapper<ICamApiNesting\>, int\)

Contour left out of the parts, by index

```csharp
public static ComWrapper<ICamApiNestingIgnoredContour> GetIgnoredContour(this ComWrapper<ICamApiNesting> nestingCom, int index)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNestingIgnoredContour](CAMAPI.GeomModel.ICamApiNestingIgnoredContour.md)\>

### <a id="CAMAPI_DotnetHelper_NestingHelper_GetPart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiNesting__System_Int32_"></a> GetPart\(ComWrapper<ICamApiNesting\>, int\)

Part by index

```csharp
public static ComWrapper<ICamApiNestingPart> GetPart(this ComWrapper<ICamApiNesting> nestingCom, int index)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNestingPart](CAMAPI.GeomModel.ICamApiNestingPart.md)\>

### <a id="CAMAPI_DotnetHelper_NestingHelper_GetPlacement_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiNesting__System_Int32_"></a> GetPlacement\(ComWrapper<ICamApiNesting\>, int\)

Placed copy by index

```csharp
public static ComWrapper<ICamApiNestingPlacement> GetPlacement(this ComWrapper<ICamApiNesting> nestingCom, int index)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNestingPlacement](CAMAPI.GeomModel.ICamApiNestingPlacement.md)\>

### <a id="CAMAPI_DotnetHelper_NestingHelper_GetSheet_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiNesting__System_Int32_"></a> GetSheet\(ComWrapper<ICamApiNesting\>, int\)

Sheet by index

```csharp
public static ComWrapper<ICamApiNestingSheet> GetSheet(this ComWrapper<ICamApiNesting> nestingCom, int index)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNestingSheet](CAMAPI.GeomModel.ICamApiNestingSheet.md)\>

### <a id="CAMAPI_DotnetHelper_NestingHelper_RemoveSheet_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiNesting__System_Int32_"></a> RemoveSheet\(ComWrapper<ICamApiNesting\>, int\)

Remove a sheet; its copies go back to the unnested ones

```csharp
public static void RemoveSheet(this ComWrapper<ICamApiNesting> nestingCom, int index)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_NestingHelper_Run_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiNesting__System_Boolean_"></a> Run\(ComWrapper<ICamApiNesting\>, bool\)

Run the nesting as the Run button does; returns when the run is over

```csharp
public static void Run(this ComWrapper<ICamApiNesting> nestingCom, bool autoAddSheets)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)\>

`autoAddSheets` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_NestingHelper_RunSheet_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiNesting__System_Int32_System_Boolean_System_Boolean_"></a> RunSheet\(ComWrapper<ICamApiNesting\>, int, bool, bool\)

Run one sheet; with keepPlaced the copies on the sheet stay and the unnested ones are added

```csharp
public static void RunSheet(this ComWrapper<ICamApiNesting> nestingCom, int sheetIndex, bool keepPlaced, bool autoAddSheets)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)\>

`sheetIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`keepPlaced` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`autoAddSheets` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

