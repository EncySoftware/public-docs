# <a id="CAMAPI_DotnetHelper_PartAndStageListHelper"></a> Class PartAndStageListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPartAndStageList](CAMAPI.PartStage.ICamApiPartAndStageList.md)

```csharp
public static class PartAndStageListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PartAndStageListHelper](CAMAPI.DotnetHelper.PartAndStageListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PartAndStageListHelper_GetPartStage_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartAndStageList__System_Int32_System_Int32_"></a> GetPartStage\(ComWrapper<ICamApiPartAndStageList\>, int, int\)

Get Part inside Stage by their indexes

```csharp
public static ComWrapper<ICamApiPartStage> GetPartStage(this ComWrapper<ICamApiPartAndStageList> listCom, int partIndex, int setupStageIndex)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartAndStageList](CAMAPI.PartStage.ICamApiPartAndStageList.md)\>

Part and stage list

`partIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Part index

`setupStageIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Setup stage index

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartStage](CAMAPI.PartStage.ICamApiPartStage.md)\>

### <a id="CAMAPI_DotnetHelper_PartAndStageListHelper_Part_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartAndStageList__System_Int32_"></a> Part\(ComWrapper<ICamApiPartAndStageList\>, int\)

List of Parts in technologist (0..PartsCount-1)

```csharp
public static ComWrapper<ICamApiPart> Part(this ComWrapper<ICamApiPartAndStageList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartAndStageList](CAMAPI.PartStage.ICamApiPartAndStageList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPart](CAMAPI.PartStage.ICamApiPart.md)\>

### <a id="CAMAPI_DotnetHelper_PartAndStageListHelper_PartsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartAndStageList__"></a> PartsCount\(ComWrapper<ICamApiPartAndStageList\>\)

Count of Parts in technologist

```csharp
public static int PartsCount(this ComWrapper<ICamApiPartAndStageList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartAndStageList](CAMAPI.PartStage.ICamApiPartAndStageList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PartAndStageListHelper_SetupStage_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartAndStageList__System_Int32_"></a> SetupStage\(ComWrapper<ICamApiPartAndStageList\>, int\)

List of Setup stages in technologist (0..SetupStagesCount-1)

```csharp
public static ComWrapper<ICamApiSetupStage> SetupStage(this ComWrapper<ICamApiPartAndStageList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartAndStageList](CAMAPI.PartStage.ICamApiPartAndStageList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetupStage](CAMAPI.PartStage.ICamApiSetupStage.md)\>

### <a id="CAMAPI_DotnetHelper_PartAndStageListHelper_SetupStagesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartAndStageList__"></a> SetupStagesCount\(ComWrapper<ICamApiPartAndStageList\>\)

Count of Setup stages in technologist

```csharp
public static int SetupStagesCount(this ComWrapper<ICamApiPartAndStageList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartAndStageList](CAMAPI.PartStage.ICamApiPartAndStageList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

