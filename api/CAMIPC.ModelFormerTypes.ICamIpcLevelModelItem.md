# <a id="CAMIPC_ModelFormerTypes_ICamIpcLevelModelItem"></a> Interface ICamIpcLevelModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("802D5616-DD98-421D-8B83-EB17E0713FBF")]
public interface ICamIpcLevelModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcLevelModelItem_LevelType"></a> LevelType

```csharp
TModelFormerLevelType LevelType { get; }
```

#### Property Value

 [TModelFormerLevelType](CAMAPI.ModelFormerTypes.TModelFormerLevelType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcLevelModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcLevelModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

