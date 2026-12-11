# <a id="CAMIPC_ModelFormerTypes_ICamIpcJobZoneModelItem"></a> Interface ICamIpcJobZoneModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("FE0B4858-1B1B-4B28-9B08-482BACF5E86E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcJobZoneModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcJobZoneModelItem_AlternateFromSide"></a> AlternateFromSide

```csharp
bool AlternateFromSide { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcJobZoneModelItem_ContactMode"></a> ContactMode

```csharp
TModelFormerZoneContactMode ContactMode { get; set; }
```

#### Property Value

 [TModelFormerZoneContactMode](CAMAPI.ModelFormerTypes.TModelFormerZoneContactMode.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcJobZoneModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcJobZoneModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

