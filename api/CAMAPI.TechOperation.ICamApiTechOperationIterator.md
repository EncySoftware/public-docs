# <a id="CAMAPI_TechOperation_ICamApiTechOperationIterator"></a> Interface ICamApiTechOperationIterator

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B2586AAE-0754-4E25-B595-524DCFCEDDBF")]
public interface ICamApiTechOperationIterator
```

## Properties

### <a id="CAMAPI_TechOperation_ICamApiTechOperationIterator_OperationsFilter"></a> OperationsFilter

```csharp
ICamApiTechOperationIteratorFilter OperationsFilter { get; set; }
```

#### Property Value

 [ICamApiTechOperationIteratorFilter](CAMAPI.TechOperation.ICamApiTechOperationIteratorFilter.md)

## Methods

### <a id="CAMAPI_TechOperation_ICamApiTechOperationIterator_Current"></a> Current\(\)

```csharp
ICamApiTechOperation Current()
```

#### Returns

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperationIterator_MoveToChild"></a> MoveToChild\(\)

```csharp
bool MoveToChild()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperationIterator_MoveToParent"></a> MoveToParent\(\)

```csharp
bool MoveToParent()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperationIterator_MoveToSibling"></a> MoveToSibling\(\)

```csharp
bool MoveToSibling()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperationIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

