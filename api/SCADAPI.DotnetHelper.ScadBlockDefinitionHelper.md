# <a id="SCADAPI_DotnetHelper_ScadBlockDefinitionHelper"></a> Class ScadBlockDefinitionHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Native operations on a geometric BlockDefinition.

```csharp
public static class ScadBlockDefinitionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadBlockDefinitionHelper](SCADAPI.DotnetHelper.ScadBlockDefinitionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadBlockDefinitionHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockDefinition__"></a> GetInfo\(ComWrapper<IScadApiBlockDefinition\>\)

GetInfo through the native SCAD status contract.

```csharp
public static TScadApiBlockDefinitionInfo GetInfo(this ComWrapper<IScadApiBlockDefinition> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)\>

#### Returns

 [TScadApiBlockDefinitionInfo](SCADAPI.Model.TScadApiBlockDefinitionInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockDefinitionHelper_Insert_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockDefinition__System_Int64_System_Double_System_Double_System_Double_"></a> Insert\(ComWrapper<IScadApiBlockDefinition\>, long, double, double, double\)

Insert the definition and return the created object. Use AsBlockInstance for its parameters.

```csharp
public static ComWrapper<IScadApiObject> Insert(this ComWrapper<IScadApiBlockDefinition> source, long planeId, double x, double y, double rotation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadBlockDefinitionHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockDefinition__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiBlockDefinition\>, out TResultStatus\)

GetInfo and return the native status.

```csharp
public static TScadApiBlockDefinitionInfo TryGetInfo(this ComWrapper<IScadApiBlockDefinition> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockDefinitionInfo](SCADAPI.Model.TScadApiBlockDefinitionInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockDefinitionHelper_TryInsert_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockDefinition__System_Int64_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryInsert\(ComWrapper<IScadApiBlockDefinition\>, long, double, double, double, out TResultStatus\)

Insert and return the native status.

```csharp
public static ComWrapper<IScadApiObject> TryInsert(this ComWrapper<IScadApiBlockDefinition> source, long planeId, double x, double y, double rotation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

