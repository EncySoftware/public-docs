# <a id="CAMIPC_DotnetHelper_ModelFormerWithTurnMachineModelHelper"></a> Class ModelFormerWithTurnMachineModelHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithTurnMachineModel](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithTurnMachineModel.md)

```csharp
public static class ModelFormerWithTurnMachineModelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithTurnMachineModelHelper](CAMIPC.DotnetHelper.ModelFormerWithTurnMachineModelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithTurnMachineModelHelper_SetItemMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithTurnMachineModel__CAMAPI_ModelFormerTypes_TModelFormerTurnMachineItemMode_"></a> SetItemMode\(ComWrapper<ICamIpcModelFormerWithTurnMachineModel\>, TModelFormerTurnMachineItemMode\)

Set the default item mode for newly added turn machine geometry items

```csharp
public static void SetItemMode(this ComWrapper<ICamIpcModelFormerWithTurnMachineModel> com, TModelFormerTurnMachineItemMode mode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithTurnMachineModel](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithTurnMachineModel.md)\>

`mode` [TModelFormerTurnMachineItemMode](CAMAPI.ModelFormerTypes.TModelFormerTurnMachineItemMode.md)

