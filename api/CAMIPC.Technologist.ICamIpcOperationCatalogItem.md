# <a id="CAMIPC_Technologist_ICamIpcOperationCatalogItem"></a> Interface ICamIpcOperationCatalogItem

Namespace: [CAMIPC.Technologist](CAMIPC.Technologist.md)  
Assembly: CAMIPC.Technologist.dll  

```csharp
[Guid("A2F7D310-2C1B-4D3E-9A6F-2B7C8D9E0B11")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcOperationCatalogItem
```

## Properties

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogItem_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogItem_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogItem_Kind"></a> Kind

```csharp
TCamApiOperationCatalogItemKind Kind { get; }
```

#### Property Value

 [TCamApiOperationCatalogItemKind](CAMAPI.Technologist.TCamApiOperationCatalogItemKind.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogItem_Order"></a> Order

```csharp
double Order { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogItem_Parent"></a> Parent

```csharp
ICamIpcOperationCatalogItem Parent { get; }
```

#### Property Value

 [ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogItem_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

