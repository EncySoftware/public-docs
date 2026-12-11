# <a id="CAMAPI_TechOperation_ICamApiMcdNodeIterator"></a> Interface ICamApiMcdNodeIterator

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("DB232E5F-19C3-4F0D-8867-5A57A1D0EC27")]
public interface ICamApiMcdNodeIterator
```

## Methods

### <a id="CAMAPI_TechOperation_ICamApiMcdNodeIterator_Current"></a> Current\(\)

```csharp
ICamApiMcdNode Current()
```

#### Returns

 [ICamApiMcdNode](CAMAPI.TechOperation.ICamApiMcdNode.md)

### <a id="CAMAPI_TechOperation_ICamApiMcdNodeIterator_MoveToChild"></a> MoveToChild\(\)

```csharp
bool MoveToChild()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiMcdNodeIterator_MoveToParent"></a> MoveToParent\(\)

```csharp
bool MoveToParent()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiMcdNodeIterator_MoveToSibling"></a> MoveToSibling\(\)

```csharp
bool MoveToSibling()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiMcdNodeIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

