# <a id="CAMAPI_DotnetHelper_TurnMachineModelItemHelper"></a> Class TurnMachineModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiTurnMachineModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnMachineModelItem.md)

```csharp
public static class TurnMachineModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TurnMachineModelItemHelper](CAMAPI.DotnetHelper.TurnMachineModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_TurnMachineModelItemHelper_ItemMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTurnMachineModelItem__"></a> ItemMode\(ComWrapper<ICamApiTurnMachineModelItem\>\)

Zone definition mode for this item

```csharp
public static TModelFormerTurnMachineItemMode ItemMode(this ComWrapper<ICamApiTurnMachineModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTurnMachineModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnMachineModelItem.md)\>

#### Returns

 [TModelFormerTurnMachineItemMode](CAMAPI.ModelFormerTypes.TModelFormerTurnMachineItemMode.md)

### <a id="CAMAPI_DotnetHelper_TurnMachineModelItemHelper_SetItemMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTurnMachineModelItem__CAMAPI_ModelFormerTypes_TModelFormerTurnMachineItemMode_"></a> SetItemMode\(ComWrapper<ICamApiTurnMachineModelItem\>, TModelFormerTurnMachineItemMode\)

Set zone definition mode for this item

```csharp
public static void SetItemMode(this ComWrapper<ICamApiTurnMachineModelItem> itemCom, TModelFormerTurnMachineItemMode value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTurnMachineModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnMachineModelItem.md)\>

`value` [TModelFormerTurnMachineItemMode](CAMAPI.ModelFormerTypes.TModelFormerTurnMachineItemMode.md)

