# <a id="CAMAPI_ModelFormerTypes_ICamApiListModelItem"></a> Interface ICamApiListModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("1C3E2F4B-3C5E-4A7E-8F4A-2B6D9E8F0C3D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiListModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiListModelItem_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiListModelItem_Add_CAMAPI_ModelFormerTypes_ICamApiModelItem_"></a> Add\(ICamApiModelItem\)

```csharp
void Add(ICamApiModelItem Item)
```

#### Parameters

`Item` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiListModelItem_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_ModelFormerTypes_ICamApiListModelItem_GetItem_System_Int32_"></a> GetItem\(int\)

```csharp
ICamApiModelItem GetItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiListModelItem_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

