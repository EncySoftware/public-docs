# <a id="CAMIPC_DotnetHelper_TurnMachineModelItemHelper"></a> Class TurnMachineModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcTurnMachineModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnMachineModelItem.md)

```csharp
public static class TurnMachineModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TurnMachineModelItemHelper](CAMIPC.DotnetHelper.TurnMachineModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_TurnMachineModelItemHelper_ItemMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnMachineModelItem__"></a> ItemMode\(ComWrapper<ICamIpcTurnMachineModelItem\>\)

Zone definition mode for this item

```csharp
public static TModelFormerTurnMachineItemMode ItemMode(this ComWrapper<ICamIpcTurnMachineModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnMachineModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnMachineModelItem.md)\>

#### Returns

 [TModelFormerTurnMachineItemMode](CAMAPI.ModelFormerTypes.TModelFormerTurnMachineItemMode.md)

### <a id="CAMIPC_DotnetHelper_TurnMachineModelItemHelper_SetItemMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnMachineModelItem__CAMAPI_ModelFormerTypes_TModelFormerTurnMachineItemMode_"></a> SetItemMode\(ComWrapper<ICamIpcTurnMachineModelItem\>, TModelFormerTurnMachineItemMode\)

Set zone definition mode for this item

```csharp
public static void SetItemMode(this ComWrapper<ICamIpcTurnMachineModelItem> itemCom, TModelFormerTurnMachineItemMode value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnMachineModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnMachineModelItem.md)\>

`value` [TModelFormerTurnMachineItemMode](CAMAPI.ModelFormerTypes.TModelFormerTurnMachineItemMode.md)

