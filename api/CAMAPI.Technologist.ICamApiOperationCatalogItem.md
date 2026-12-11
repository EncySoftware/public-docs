# <a id="CAMAPI_Technologist_ICamApiOperationCatalogItem"></a> Interface ICamApiOperationCatalogItem

Namespace: [CAMAPI.Technologist](CAMAPI.Technologist.md)  
Assembly: CAMAPI.Technologist.dll  

```csharp
[Guid("B1E6C4A0-2D7F-4A11-9C33-0A1B2C3D4E01")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiOperationCatalogItem
```

## Properties

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogItem_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogItem_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogItem_Kind"></a> Kind

```csharp
TCamApiOperationCatalogItemKind Kind { get; }
```

#### Property Value

 [TCamApiOperationCatalogItemKind](CAMAPI.Technologist.TCamApiOperationCatalogItemKind.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogItem_Order"></a> Order

```csharp
double Order { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogItem_Parent"></a> Parent

```csharp
ICamApiOperationCatalogItem Parent { get; }
```

#### Property Value

 [ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogItem_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

