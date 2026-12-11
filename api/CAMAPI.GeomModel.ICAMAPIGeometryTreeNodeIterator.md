# <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator"></a> Interface ICAMAPIGeometryTreeNodeIterator

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[Guid("3923813E-2591-43EC-A80F-28C77BD552D2")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPIGeometryTreeNodeIterator
```

## Methods

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator_Current"></a> Current\(\)

```csharp
ICAMAPIGeometryTreeNode Current()
```

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator_MoveToChild"></a> MoveToChild\(\)

```csharp
bool MoveToChild()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator_MoveToParent"></a> MoveToParent\(\)

```csharp
bool MoveToParent()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator_MoveToSibling"></a> MoveToSibling\(\)

```csharp
bool MoveToSibling()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

