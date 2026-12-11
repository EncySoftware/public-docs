# <a id="SCADIPC_DotnetHelper_ScadIpcBlockDefinitionHelper"></a> Class ScadIpcBlockDefinitionHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcBlockDefinitionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcBlockDefinitionHelper](SCADIPC.DotnetHelper.ScadIpcBlockDefinitionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockDefinitionHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockDefinition__"></a> GetInfo\(ComWrapper<IScadIpcBlockDefinition\>\)

```csharp
public static TScadApiBlockDefinitionInfo GetInfo(this ComWrapper<IScadIpcBlockDefinition> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)\>

#### Returns

 [TScadApiBlockDefinitionInfo](SCADAPI.Model.TScadApiBlockDefinitionInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockDefinitionHelper_Insert_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockDefinition__System_Int64_System_Double_System_Double_System_Double_"></a> Insert\(ComWrapper<IScadIpcBlockDefinition\>, long, double, double, double\)

Insert the native definition in the specified plane of this drawing.
            X/Y are local model units, Rotation is radians. Native parameters start at
            definition defaults; one Undo step. Definitions with insertions of other definitions
            and hatches inside are inserted too. Returns the created object; use AsBlockInstance
            for its parameters.

```csharp
public static ComWrapper<IScadIpcObject> Insert(this ComWrapper<IScadIpcBlockDefinition> source, long planeId, double x, double y, double rotation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockDefinitionHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockDefinition__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcBlockDefinition\>, out TResultStatus\)

```csharp
public static TScadApiBlockDefinitionInfo TryGetInfo(this ComWrapper<IScadIpcBlockDefinition> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockDefinitionInfo](SCADAPI.Model.TScadApiBlockDefinitionInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockDefinitionHelper_TryInsert_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockDefinition__System_Int64_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryInsert\(ComWrapper<IScadIpcBlockDefinition\>, long, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryInsert(this ComWrapper<IScadIpcBlockDefinition> source, long planeId, double x, double y, double rotation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

