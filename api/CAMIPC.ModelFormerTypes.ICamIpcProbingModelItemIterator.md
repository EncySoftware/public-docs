# <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingModelItemIterator"></a> Interface ICamIpcProbingModelItemIterator

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("BB8E1CA6-FB68-4DBE-A02C-9BE25C7B5FCA")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcProbingModelItemIterator
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingModelItemIterator_Current"></a> Current\(\)

```csharp
ICamIpcProbingModelItem Current()
```

#### Returns

 [ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingModelItemIterator_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingModelItemIterator_MoveToChild"></a> MoveToChild\(\)

```csharp
bool MoveToChild()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingModelItemIterator_MoveToParent"></a> MoveToParent\(\)

```csharp
bool MoveToParent()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingModelItemIterator_MoveToSibling"></a> MoveToSibling\(\)

```csharp
bool MoveToSibling()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingModelItemIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

