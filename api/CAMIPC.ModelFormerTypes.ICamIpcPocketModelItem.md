# <a id="CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem"></a> Interface ICamIpcPocketModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("625847CD-FD22-4F96-AD27-02961749F071")]
public interface ICamIpcPocketModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem_AlternateFrontSide"></a> AlternateFrontSide

```csharp
bool AlternateFrontSide { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem_ContactMode"></a> ContactMode

```csharp
TModelFormerZoneContactMode ContactMode { get; set; }
```

#### Property Value

 [TModelFormerZoneContactMode](CAMAPI.ModelFormerTypes.TModelFormerZoneContactMode.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

