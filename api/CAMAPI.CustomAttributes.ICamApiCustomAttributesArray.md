# <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray"></a> Interface ICamApiCustomAttributesArray

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[Guid("6BB81940-EF97-457F-B4D4-C0AA1A23B927")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCustomAttributesArray : ICamApiCustomAttribute
```

#### Implements

[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_DefaultAttributeType"></a> DefaultAttributeType

```csharp
ICamApiCustomAttribute DefaultAttributeType { get; set; }
```

#### Property Value

 [ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_DefaultTypeID"></a> DefaultTypeID

```csharp
Guid DefaultTypeID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_Description"></a> Description

```csharp
string Description { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_InstanceID"></a> InstanceID

```csharp
Guid InstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_IsUntyped"></a> IsUntyped

```csharp
bool IsUntyped { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_ItemInstanceID_System_Int32_"></a> ItemInstanceID\[int\]

```csharp
Guid ItemInstanceID[int Index] { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_ItemTypeID_System_Int32_"></a> ItemTypeID\[int\]

```csharp
Guid ItemTypeID[int Index] { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_ParentInstanceID"></a> ParentInstanceID

```csharp
Guid ParentInstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_Transparent"></a> Transparent

```csharp
bool Transparent { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_TypeCategoryID"></a> TypeCategoryID

```csharp
Guid TypeCategoryID { get; set; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_TypeID"></a> TypeID

```csharp
Guid TypeID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_ValueType"></a> ValueType

```csharp
TCustomAttributeValueType ValueType { get; }
```

#### Property Value

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_AddItemAt_System_Guid_System_Guid_System_Int32_"></a> AddItemAt\(Guid, Guid, int\)

```csharp
int AddItemAt(Guid InstanceID, Guid TypeID, int atIndex)
```

#### Parameters

`InstanceID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`TypeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`atIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_IndexOfInstanceID_System_Guid_"></a> IndexOfInstanceID\(Guid\)

```csharp
int IndexOfInstanceID(Guid InstanceID)
```

#### Parameters

`InstanceID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_IndexOfTypeID_System_Guid_"></a> IndexOfTypeID\(Guid\)

```csharp
int IndexOfTypeID(Guid TypeID)
```

#### Parameters

`TypeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_MoveItem_System_Int32_System_Int32_"></a> MoveItem\(int, int\)

```csharp
bool MoveItem(int fromIndex, int toIndex)
```

#### Parameters

`fromIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`toIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesArray_RemoveItem_System_Int32_"></a> RemoveItem\(int\)

```csharp
bool RemoveItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

