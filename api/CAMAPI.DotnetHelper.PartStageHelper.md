# <a id="CAMAPI_DotnetHelper_PartStageHelper"></a> Class PartStageHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPartStage](CAMAPI.PartStage.ICamApiPartStage.md)

```csharp
public static class PartStageHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PartStageHelper](CAMAPI.DotnetHelper.PartStageHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PartStageHelper_Machine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartStage__"></a> Machine\(ComWrapper<ICamApiPartStage\>\)

Get machine instance

```csharp
public static ComWrapper<ICamApiMachine> Machine(this ComWrapper<ICamApiPartStage> partStageCom)
```

#### Parameters

`partStageCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartStage](CAMAPI.PartStage.ICamApiPartStage.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

### <a id="CAMAPI_DotnetHelper_PartStageHelper_PartIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartStage__"></a> PartIndex\(ComWrapper<ICamApiPartStage\>\)

Internal Identifier of the setup stage to ask by ICamApiTechnologist.Part[]

```csharp
public static int PartIndex(this ComWrapper<ICamApiPartStage> partStageCom)
```

#### Parameters

`partStageCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartStage](CAMAPI.PartStage.ICamApiPartStage.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PartStageHelper_SetupStageIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartStage__"></a> SetupStageIndex\(ComWrapper<ICamApiPartStage\>\)

Internal Identifier of the setup stage to ask by ICamApiTechnologist.SetupStage[]

```csharp
public static int SetupStageIndex(this ComWrapper<ICamApiPartStage> partStageCom)
```

#### Parameters

`partStageCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartStage](CAMAPI.PartStage.ICamApiPartStage.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PartStageHelper_WorkpieceCoordinateSystem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartStage__"></a> WorkpieceCoordinateSystem\(ComWrapper<ICamApiPartStage\>\)

Workpiece coordinate system of the part stage

```csharp
public static ComWrapper<ICamApiWorkpieceCoordinateSystem> WorkpieceCoordinateSystem(this ComWrapper<ICamApiPartStage> partStageCom)
```

#### Parameters

`partStageCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartStage](CAMAPI.PartStage.ICamApiPartStage.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)\>

### <a id="CAMAPI_DotnetHelper_PartStageHelper_WorkpieceSetup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartStage__"></a> WorkpieceSetup\(ComWrapper<ICamApiPartStage\>\)

Setup of workpiece

```csharp
public static ComWrapper<ICamApiWorkpieceSetup> WorkpieceSetup(this ComWrapper<ICamApiPartStage> partStageCom)
```

#### Parameters

`partStageCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartStage](CAMAPI.PartStage.ICamApiPartStage.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceSetup](CAMAPI.Workpiece.ICamApiWorkpieceSetup.md)\>

