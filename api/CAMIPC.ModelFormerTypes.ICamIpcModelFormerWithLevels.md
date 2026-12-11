# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithLevels"></a> Interface ICamIpcModelFormerWithLevels

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("FE8A4A8A-8D0B-4DE6-AFCC-A6E1043EC4E6")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelFormerWithLevels
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithLevels_AddLevelSelected_CAMAPI_ModelFormerTypes_TModelFormerLevelType_"></a> AddLevelSelected\(TModelFormerLevelType\)

```csharp
ICamIpcListModelItem AddLevelSelected(TModelFormerLevelType LevelType)
```

#### Parameters

`LevelType` [TModelFormerLevelType](CAMAPI.ModelFormerTypes.TModelFormerLevelType.md)

#### Returns

 [ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithLevels_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithLevels_SupportsLevel_CAMAPI_ModelFormerTypes_TModelFormerLevelType_"></a> SupportsLevel\(TModelFormerLevelType\)

```csharp
bool SupportsLevel(TModelFormerLevelType LevelType)
```

#### Parameters

`LevelType` [TModelFormerLevelType](CAMAPI.ModelFormerTypes.TModelFormerLevelType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

