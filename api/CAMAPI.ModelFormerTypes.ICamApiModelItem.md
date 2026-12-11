# <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem"></a> Interface ICamApiModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("4E798697-444E-49FE-BEF7-F0DAB700B645")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_ClassName"></a> ClassName

```csharp
string ClassName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_ExtensionId"></a> ExtensionId

```csharp
string ExtensionId { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_ID"></a> ID

```csharp
string ID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_IsEmpty"></a> IsEmpty

```csharp
bool IsEmpty { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_IsRemovable"></a> IsRemovable

```csharp
bool IsRemovable { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_IsSelected"></a> IsSelected

```csharp
bool IsSelected { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_IsVisible"></a> IsVisible

```csharp
bool IsVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_ItemGUID"></a> ItemGUID

```csharp
Guid ItemGUID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_ItemType"></a> ItemType

```csharp
TModelItemType ItemType { get; }
```

#### Property Value

 [TModelItemType](CAMAPI.ModelFormerTypes.TModelItemType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_Role"></a> Role

```csharp
TModelItemRole Role { get; }
```

#### Property Value

 [TModelItemRole](CAMAPI.ModelFormerTypes.TModelItemRole.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_XmlID"></a> XmlID

```csharp
Guid XmlID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelItem_Clear"></a> Clear\(\)

```csharp
void Clear()
```

