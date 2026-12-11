# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem"></a> Interface ICamIpcModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("90DF04CF-8B1A-4C19-847D-84473C6A64EA")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_ExtensionId"></a> ExtensionId

```csharp
string ExtensionId { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_ID"></a> ID

```csharp
string ID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_IsEmpty"></a> IsEmpty

```csharp
bool IsEmpty { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_IsRemovable"></a> IsRemovable

```csharp
bool IsRemovable { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_IsSelected"></a> IsSelected

```csharp
bool IsSelected { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_IsVisible"></a> IsVisible

```csharp
bool IsVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_ItemGUID"></a> ItemGUID

```csharp
Guid ItemGUID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_ItemType"></a> ItemType

```csharp
TModelItemType ItemType { get; }
```

#### Property Value

 [TModelItemType](CAMAPI.ModelFormerTypes.TModelItemType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_Role"></a> Role

```csharp
TModelItemRole Role { get; }
```

#### Property Value

 [TModelItemRole](CAMAPI.ModelFormerTypes.TModelItemRole.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_XmlID"></a> XmlID

```csharp
Guid XmlID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

