# <a id="CAMAPI_ModelFormerTypes_ICamApiProbingModelItemIterator"></a> Interface ICamApiProbingModelItemIterator

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5E58BD50-C39B-49E2-920C-62D5CB74587B")]
public interface ICamApiProbingModelItemIterator
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingModelItemIterator_Current"></a> Current\(\)

```csharp
ICamApiProbingModelItem Current()
```

#### Returns

 [ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingModelItemIterator_MoveToChild"></a> MoveToChild\(\)

```csharp
bool MoveToChild()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingModelItemIterator_MoveToParent"></a> MoveToParent\(\)

```csharp
bool MoveToParent()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingModelItemIterator_MoveToSibling"></a> MoveToSibling\(\)

```csharp
bool MoveToSibling()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingModelItemIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

