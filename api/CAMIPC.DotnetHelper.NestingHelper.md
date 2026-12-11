# <a id="CAMIPC_DotnetHelper_NestingHelper"></a> Class NestingHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md) and the nesting entry points of the geometry model

```csharp
public static class NestingHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NestingHelper](CAMIPC.DotnetHelper.NestingHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_NestingHelper_AddSheet_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__"></a> AddSheet\(ComWrapper<ICamIpcNesting\>\)

Add a sheet of the last sheet's size

```csharp
public static ComWrapper<ICamIpcNestingSheet> AddSheet(this ComWrapper<ICamIpcNesting> nestingCom)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNestingSheet](CAMIPC.GeomModel.ICamIpcNestingSheet.md)\>

### <a id="CAMIPC_DotnetHelper_NestingHelper_AsNesting_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> AsNesting\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Nesting of the node; a null wrapper when the node is not a nesting

```csharp
public static ComWrapper<ICamIpcNesting> AsNesting(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

### <a id="CAMIPC_DotnetHelper_NestingHelper_CancelRun_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__"></a> CancelRun\(ComWrapper<ICamIpcNesting\>\)

Stop the running run; the sheets keep what was laid out. Reaches a run started with [RunAsync(ComWrapper\<ICamIpcNesting\>, ComWrapper\<ICamIpcApplication\>, bool, int)](CAMIPC.DotnetHelper.NestingHelper.md#CAMIPC_DotnetHelper_NestingHelper_RunAsync_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Boolean_System_Int32_).

```csharp
public static void CancelRun(this ComWrapper<ICamIpcNesting> nestingCom)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

### <a id="CAMIPC_DotnetHelper_NestingHelper_CreateNesting_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> CreateNesting\(ComWrapper<ICamIpcGeometryModel\>, ComWrapper<ICamIpcGeometryTreeNode\>\)

Create a nesting from the curves of the source node and the nodes under it; returns the new nesting node.
The contours the nesting could not read are listed by the nesting's GetIgnoredContour.

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> CreateNesting(this ComWrapper<ICamIpcGeometryModel> modelCom, ComWrapper<ICamIpcGeometryTreeNode> sourceNodeCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`sourceNodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_NestingHelper_GetIgnoredContour_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__System_Int32_"></a> GetIgnoredContour\(ComWrapper<ICamIpcNesting\>, int\)

Contour left out of the parts, by index

```csharp
public static ComWrapper<ICamIpcNestingIgnoredContour> GetIgnoredContour(this ComWrapper<ICamIpcNesting> nestingCom, int index)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNestingIgnoredContour](CAMIPC.GeomModel.ICamIpcNestingIgnoredContour.md)\>

### <a id="CAMIPC_DotnetHelper_NestingHelper_GetPart_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__System_Int32_"></a> GetPart\(ComWrapper<ICamIpcNesting\>, int\)

Part by index

```csharp
public static ComWrapper<ICamIpcNestingPart> GetPart(this ComWrapper<ICamIpcNesting> nestingCom, int index)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNestingPart](CAMIPC.GeomModel.ICamIpcNestingPart.md)\>

### <a id="CAMIPC_DotnetHelper_NestingHelper_GetPlacement_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__System_Int32_"></a> GetPlacement\(ComWrapper<ICamIpcNesting\>, int\)

Placed copy by index

```csharp
public static ComWrapper<ICamIpcNestingPlacement> GetPlacement(this ComWrapper<ICamIpcNesting> nestingCom, int index)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNestingPlacement](CAMIPC.GeomModel.ICamIpcNestingPlacement.md)\>

### <a id="CAMIPC_DotnetHelper_NestingHelper_GetSheet_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__System_Int32_"></a> GetSheet\(ComWrapper<ICamIpcNesting\>, int\)

Sheet by index

```csharp
public static ComWrapper<ICamIpcNestingSheet> GetSheet(this ComWrapper<ICamIpcNesting> nestingCom, int index)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNestingSheet](CAMIPC.GeomModel.ICamIpcNestingSheet.md)\>

### <a id="CAMIPC_DotnetHelper_NestingHelper_RemoveSheet_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__System_Int32_"></a> RemoveSheet\(ComWrapper<ICamIpcNesting\>, int\)

Remove a sheet; its copies go back to the unnested ones. The last sheet is not removed.

```csharp
public static void RemoveSheet(this ComWrapper<ICamIpcNesting> nestingCom, int index)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_NestingHelper_Run_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__System_Boolean_System_Int32_"></a> Run\(ComWrapper<ICamIpcNesting\>, bool, int\)

Run the nesting as the Run button does; returns when the run is over. CAM calculates it outside its main
thread, but the IPC connection of the application is held all the while, so CancelRun, IsRunning and
RunProgress cannot be asked meanwhile: use [RunAsync(ComWrapper\<ICamIpcNesting\>, ComWrapper\<ICamIpcApplication\>, bool, int)](CAMIPC.DotnetHelper.NestingHelper.md#CAMIPC_DotnetHelper_NestingHelper_RunAsync_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Boolean_System_Int32_) for that.

```csharp
public static void Run(this ComWrapper<ICamIpcNesting> nestingCom, bool autoAddSheets, int timeoutMs = 600000)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

`autoAddSheets` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`timeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_NestingHelper_RunAsync_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Boolean_System_Int32_"></a> RunAsync\(ComWrapper<ICamIpcNesting\>, ComWrapper<ICamIpcApplication\>, bool, int\)

Start the run as the Run button does and return as soon as CAM has started it, or has already finished it.
The run goes on in a sub-thread of CAM: from here on IsRunning is false only once the run is over, and
[CancelRun(ComWrapper\<ICamIpcNesting\>)](CAMIPC.DotnetHelper.NestingHelper.md#CAMIPC_DotnetHelper_NestingHelper_CancelRun_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__) stops it. Until it ends the other calls to any nesting are refused. Its error, if
any, reaches the application only through the asynchronous verdict: call
[StartAsyncWork(ComWrapper\<ICamIpcApplication\>)](CAMIPC.DotnetHelper.ApplicationHelper.md#CAMIPC_DotnetHelper_ApplicationHelper_StartAsyncWork_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__) before and [WaitForAsyncWork(ComWrapper\<ICamIpcApplication\>, int)](CAMIPC.DotnetHelper.ApplicationHelper.md#CAMIPC_DotnetHelper_ApplicationHelper_WaitForAsyncWork_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Int32_)
after the run. The run waits in the same queue of CAM as the other asynchronous work of the application;
startTimeoutMs bounds that wait.

```csharp
public static void RunAsync(this ComWrapper<ICamIpcNesting> nestingCom, ComWrapper<ICamIpcApplication> app, bool autoAddSheets, int startTimeoutMs = 600000)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`autoAddSheets` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`startTimeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Exceptions

 [TimeoutException](https://learn.microsoft.com/dotnet/api/system.timeoutexception)

CAM did not start the run within startTimeoutMs; the run stays in its queue and starts later

### <a id="CAMIPC_DotnetHelper_NestingHelper_RunSheet_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__System_Int32_System_Boolean_System_Boolean_System_Int32_"></a> RunSheet\(ComWrapper<ICamIpcNesting\>, int, bool, bool, int\)

Run one sheet; with keepPlaced the copies on the sheet stay and the unnested ones are added

```csharp
public static void RunSheet(this ComWrapper<ICamIpcNesting> nestingCom, int sheetIndex, bool keepPlaced, bool autoAddSheets, int timeoutMs = 600000)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

`sheetIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`keepPlaced` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`autoAddSheets` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`timeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_NestingHelper_RunSheetAsync_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Int32_System_Boolean_System_Boolean_System_Int32_"></a> RunSheetAsync\(ComWrapper<ICamIpcNesting\>, ComWrapper<ICamIpcApplication\>, int, bool, bool, int\)

Start the run of one sheet and return as soon as CAM has started it, as [RunAsync(ComWrapper\<ICamIpcNesting\>, ComWrapper\<ICamIpcApplication\>, bool, int)](CAMIPC.DotnetHelper.NestingHelper.md#CAMIPC_DotnetHelper_NestingHelper_RunAsync_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcNesting__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Boolean_System_Int32_) does

```csharp
public static void RunSheetAsync(this ComWrapper<ICamIpcNesting> nestingCom, ComWrapper<ICamIpcApplication> app, int sheetIndex, bool keepPlaced, bool autoAddSheets, int startTimeoutMs = 600000)
```

#### Parameters

`nestingCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)\>

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`sheetIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`keepPlaced` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`autoAddSheets` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`startTimeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Exceptions

 [TimeoutException](https://learn.microsoft.com/dotnet/api/system.timeoutexception)

CAM did not start the run within startTimeoutMs; the run stays in its queue and starts later

