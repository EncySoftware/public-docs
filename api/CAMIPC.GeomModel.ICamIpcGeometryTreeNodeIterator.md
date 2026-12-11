# <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNodeIterator"></a> Interface ICamIpcGeometryTreeNodeIterator

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("BDB4A756-EB85-4461-8E8A-7F28E104ECA3")]
public interface ICamIpcGeometryTreeNodeIterator
```

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNodeIterator_Current"></a> Current\(\)

```csharp
ICamIpcGeometryTreeNode Current()
```

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNodeIterator_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNodeIterator_MoveToChild"></a> MoveToChild\(\)

```csharp
bool MoveToChild()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNodeIterator_MoveToParent"></a> MoveToParent\(\)

```csharp
bool MoveToParent()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNodeIterator_MoveToSibling"></a> MoveToSibling\(\)

```csharp
bool MoveToSibling()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNodeIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

