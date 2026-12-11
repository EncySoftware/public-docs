# <a id="CAMIPC_ModelFormerTypes_ICamIpcAreaModelItem"></a> Interface ICamIpcAreaModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("F0A1B2C3-D4E5-4A6B-8C7D-9E0F1A2B3C4D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcAreaModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcAreaModelItem_Mode"></a> Mode

```csharp
TModelFormerAreaMode Mode { get; set; }
```

#### Property Value

 [TModelFormerAreaMode](CAMAPI.ModelFormerTypes.TModelFormerAreaMode.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcAreaModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcAreaModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

