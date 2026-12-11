# <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray"></a> Interface ICamApiCustomAttributesTreeNodesArray

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[Guid("5697D413-9FD5-4CE2-8062-4556D272BCCF")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCustomAttributesTreeNodesArray
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray_Count"></a> Count

```csharp
int Count { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray_DefaultTypeID"></a> DefaultTypeID

```csharp
Guid DefaultTypeID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray_Item_System_Int32_"></a> Item\[int\]

```csharp
ICamApiCustomAttributesTreeNode Item[int Index] { get; }
```

#### Property Value

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray_AddNewItemOfTypeID_System_Guid_System_Int32_"></a> AddNewItemOfTypeID\(Guid, int\)

```csharp
int AddNewItemOfTypeID(Guid TypeID, int insertAtIndex)
```

#### Parameters

`TypeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`insertAtIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray_AddNewItemOfTypeName_System_String_System_Int32_"></a> AddNewItemOfTypeName\(string, int\)

```csharp
int AddNewItemOfTypeName(string TypeName, int insertAtIndex)
```

#### Parameters

`TypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`insertAtIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray_IndexOfInstanceID_System_Guid_"></a> IndexOfInstanceID\(Guid\)

```csharp
int IndexOfInstanceID(Guid InstanceID)
```

#### Parameters

`InstanceID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray_IndexOfTypeID_System_Guid_"></a> IndexOfTypeID\(Guid\)

```csharp
int IndexOfTypeID(Guid TypeID)
```

#### Parameters

`TypeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray_MoveItem_System_Int32_System_Int32_"></a> MoveItem\(int, int\)

```csharp
bool MoveItem(int fromIndex, int toIndex)
```

#### Parameters

`fromIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`toIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray_RemoveItem_System_Int32_"></a> RemoveItem\(int\)

```csharp
bool RemoveItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

