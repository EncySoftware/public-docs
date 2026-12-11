# <a id="CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction"></a> Interface ICamIpcCustomPropGroupProbingAction

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("66F489B0-8D52-4A66-9680-892B53155803")]
public interface ICamIpcCustomPropGroupProbingAction
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction_GroupCaption"></a> GroupCaption

```csharp
string GroupCaption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction_PropCount"></a> PropCount

```csharp
int PropCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction_AddProp"></a> AddProp\(\)

```csharp
ICamIpcCustomProbingAction AddProp()
```

#### Returns

 [ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction_GetProp_System_Int32_"></a> GetProp\(int\)

```csharp
ICamIpcCustomProbingAction GetProp(int ItemIndex)
```

#### Parameters

`ItemIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)

