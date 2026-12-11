# <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator"></a> Interface ICamApiCustomAttributesTreeIterator

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[Guid("3DA0CD2C-33A9-47FA-9AFA-3A4AF42B3B95")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCustomAttributesTreeIterator
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator_CurrentNode"></a> CurrentNode

```csharp
ICamApiCustomAttributesTreeNode CurrentNode { get; }
```

#### Property Value

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator_HideUndefinedNodes"></a> HideUndefinedNodes

```csharp
bool HideUndefinedNodes { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator_Assign_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator_"></a> Assign\(ICamApiCustomAttributesTreeIterator\)

```csharp
void Assign(ICamApiCustomAttributesTreeIterator source)
```

#### Parameters

`source` [ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator_GetCopy"></a> GetCopy\(\)

```csharp
ICamApiCustomAttributesTreeIterator GetCopy()
```

#### Returns

 [ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator_IsEqual_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator_"></a> IsEqual\(ICamApiCustomAttributesTreeIterator\)

```csharp
bool IsEqual(ICamApiCustomAttributesTreeIterator iterator)
```

#### Parameters

`iterator` [ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator_MoveToChild"></a> MoveToChild\(\)

```csharp
bool MoveToChild()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator_MoveToParent"></a> MoveToParent\(\)

```csharp
bool MoveToParent()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator_MoveToSibling"></a> MoveToSibling\(\)

```csharp
bool MoveToSibling()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

