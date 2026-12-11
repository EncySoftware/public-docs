# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPocket"></a> Interface ICamIpcModelFormerWithPocket

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B7C8D9E0-F1A2-4D14-5C6D-E7F8A9B0C1D2")]
public interface ICamIpcModelFormerWithPocket
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPocket_AddPocketFromFeature_CAMIPC_FeatureFinder_ICamIpcFeature_"></a> AddPocketFromFeature\(ICamIpcFeature\)

```csharp
ICamIpcListModelItem AddPocketFromFeature(ICamIpcFeature Feature)
```

#### Parameters

`Feature` [ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)

#### Returns

 [ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPocket_AddPocketSelected"></a> AddPocketSelected\(\)

```csharp
ICamIpcListModelItem AddPocketSelected()
```

#### Returns

 [ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPocket_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

