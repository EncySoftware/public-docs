# <a id="CAMAPI_ViewPort_ICamApiVisualObjectIterator"></a> Interface ICamApiVisualObjectIterator

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("4CC71D07-3678-46DA-B2A3-658A688B0B1C")]
public interface ICamApiVisualObjectIterator
```

## Methods

### <a id="CAMAPI_ViewPort_ICamApiVisualObjectIterator_Current"></a> Current\(\)

```csharp
ICamApiVisualObject Current()
```

#### Returns

 [ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)

### <a id="CAMAPI_ViewPort_ICamApiVisualObjectIterator_MoveToChild"></a> MoveToChild\(\)

```csharp
bool MoveToChild()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiVisualObjectIterator_MoveToParent"></a> MoveToParent\(\)

```csharp
bool MoveToParent()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiVisualObjectIterator_MoveToSibling"></a> MoveToSibling\(\)

```csharp
bool MoveToSibling()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiVisualObjectIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

