# <a id="CAMIPC_ModelFormerTypes_ICamIpcListModelItem"></a> Interface ICamIpcListModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9399DB53-4972-476E-8B75-54348925E2ED")]
public interface ICamIpcListModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcListModelItem_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcListModelItem_Add_CAMIPC_ModelFormerTypes_ICamIpcModelItem_"></a> Add\(ICamIpcModelItem\)

```csharp
void Add(ICamIpcModelItem Item)
```

#### Parameters

`Item` [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcListModelItem_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_ModelFormerTypes_ICamIpcListModelItem_GetItem_System_Int32_"></a> GetItem\(int\)

```csharp
ICamIpcModelItem GetItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcListModelItem_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

