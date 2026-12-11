# <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection"></a> Interface ICamApiCustomAttributesCollection

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7048EC4F-C59C-4888-BCDA-1C085063B66D")]
public interface ICamApiCustomAttributesCollection
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection_Attribute_System_Int32_"></a> Attribute\[int\]

```csharp
ICamApiCustomAttribute Attribute[int Index] { get; }
```

#### Property Value

 [ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection_AddAttribute_CAMAPI_CustomAttributes_ICamApiCustomAttribute_"></a> AddAttribute\(ICamApiCustomAttribute\)

```csharp
int AddAttribute(ICamApiCustomAttribute attr)
```

#### Parameters

`attr` [ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection_IndexOfAttributeID_System_Guid_"></a> IndexOfAttributeID\(Guid\)

```csharp
int IndexOfAttributeID(Guid attributeID)
```

#### Parameters

`attributeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection_IndexOfAttributeTypeID_System_Guid_"></a> IndexOfAttributeTypeID\(Guid\)

```csharp
int IndexOfAttributeTypeID(Guid TypeID)
```

#### Parameters

`TypeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection_RemoveAttribute_System_Int32_"></a> RemoveAttribute\(int\)

```csharp
void RemoveAttribute(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

