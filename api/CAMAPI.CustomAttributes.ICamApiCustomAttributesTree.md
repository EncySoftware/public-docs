# <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree"></a> Interface ICamApiCustomAttributesTree

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[Guid("FB972D43-C08A-4D4C-9ECC-6DB322D5A106")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCustomAttributesTree
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_Arr"></a> Arr

```csharp
ICamApiCustomAttributesArrayValueIndexer Arr { get; }
```

#### Property Value

 [ICamApiCustomAttributesArrayValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesArrayValueIndexer.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_AsArray"></a> AsArray

```csharp
ICamApiCustomAttributesTreeNodesArray AsArray { get; }
```

#### Property Value

 [ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_Bol"></a> Bol

```csharp
ICamApiCustomAttributesBooleanValueIndexer Bol { get; }
```

#### Property Value

 [ICamApiCustomAttributesBooleanValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesBooleanValueIndexer.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_Flt"></a> Flt

```csharp
ICamApiCustomAttributesFloatValueIndexer Flt { get; }
```

#### Property Value

 [ICamApiCustomAttributesFloatValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesFloatValueIndexer.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_Int"></a> Int

```csharp
ICamApiCustomAttributesIntegerValueIndexer Int { get; }
```

#### Property Value

 [ICamApiCustomAttributesIntegerValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesIntegerValueIndexer.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_Root"></a> Root

```csharp
ICamApiCustomAttributesTreeNode Root { get; }
```

#### Property Value

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_Str"></a> Str

```csharp
ICamApiCustomAttributesStringValueIndexer Str { get; }
```

#### Property Value

 [ICamApiCustomAttributesStringValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesStringValueIndexer.md)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_ClearAllUndefinedAttributes"></a> ClearAllUndefinedAttributes\(\)

```csharp
bool ClearAllUndefinedAttributes()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_CreateIterator"></a> CreateIterator\(\)

```csharp
ICamApiCustomAttributesTreeIterator CreateIterator()
```

#### Returns

 [ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_FindNodeByInstanceID_System_Guid_System_Boolean_"></a> FindNodeByInstanceID\(Guid, bool\)

```csharp
ICamApiCustomAttributesTreeNode FindNodeByInstanceID(Guid InstanceID, bool Deep)
```

#### Parameters

`InstanceID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`Deep` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_FindNodeByName_System_String_"></a> FindNodeByName\(string\)

```csharp
ICamApiCustomAttributesTreeNode FindNodeByName(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_FindNodeByTypeID_System_Guid_System_Boolean_"></a> FindNodeByTypeID\(Guid, bool\)

```csharp
ICamApiCustomAttributesTreeNode FindNodeByTypeID(Guid TypeID, bool Deep)
```

#### Parameters

`TypeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`Deep` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTree_HasNode_System_String_"></a> HasNode\(string\)

```csharp
bool HasNode(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

