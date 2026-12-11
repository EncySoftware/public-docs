# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems"></a> Interface ICamIpcModelFormerSupportedItems

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("D820B9BB-614B-493B-AA1E-FC0D725D8549")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelFormerSupportedItems
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_AllowDoubleItems_System_Int32_"></a> AllowDoubleItems\[int\]

```csharp
bool AllowDoubleItems[int i] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_ItemCaption_System_Int32_"></a> ItemCaption\[int\]

```csharp
string ItemCaption[int i] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_ItemHint_System_Int32_"></a> ItemHint\[int\]

```csharp
string ItemHint[int i] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_ItemID_System_Int32_"></a> ItemID\[int\]

```csharp
string ItemID[int i] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_ItemIconFile_System_Int32_"></a> ItemIconFile\[int\]

```csharp
string ItemIconFile[int i] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_ItemType_System_Int32_"></a> ItemType\[int\]

```csharp
Guid ItemType[int i] { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_ItemTypeName_System_Int32_"></a> ItemTypeName\[int\]

```csharp
string ItemTypeName[int i] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_ItemVisible_System_Int32_"></a> ItemVisible\[int\]

```csharp
bool ItemVisible[int i] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_ItemXMLProp_System_Int32_"></a> ItemXMLProp\[int\]

```csharp
ICamIpcXmlPropPointer ItemXMLProp[int i] { get; }
```

#### Property Value

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_AddItem_System_String_System_Guid_System_String_System_String_System_String_System_String_System_Boolean_CAMIPC_XmlProp_ICamIpcXmlPropPointer_"></a> AddItem\(string, Guid, string, string, string, string, bool, ICamIpcXmlPropPointer\)

```csharp
int AddItem(string ItemID, Guid ItemType, string ItemTypeName, string ItemCaption, string ItemHint, string ItemIconFile, bool AllowDoubleItems, ICamIpcXmlPropPointer ItemXMLProp)
```

#### Parameters

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`ItemTypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemCaption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemHint` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemIconFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AllowDoubleItems` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ItemXMLProp` [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerSupportedItems_IndexOfItem_System_String_"></a> IndexOfItem\(string\)

```csharp
int IndexOfItem(string AnItemID)
```

#### Parameters

`AnItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

