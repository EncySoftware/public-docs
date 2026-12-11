# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems"></a> Interface ICamApiModelFormerSupportedItems

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("52712A88-0BEB-48F6-AD0F-CE641DB067B1")]
public interface ICamApiModelFormerSupportedItems
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_AllowDoubleItems_System_Int32_"></a> AllowDoubleItems\[int\]

```csharp
bool AllowDoubleItems[int Index] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_ItemCaption_System_Int32_"></a> ItemCaption\[int\]

```csharp
string ItemCaption[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_ItemHint_System_Int32_"></a> ItemHint\[int\]

```csharp
string ItemHint[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_ItemID_System_Int32_"></a> ItemID\[int\]

```csharp
string ItemID[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_ItemIconFile_System_Int32_"></a> ItemIconFile\[int\]

```csharp
string ItemIconFile[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_ItemType_System_Int32_"></a> ItemType\[int\]

```csharp
Guid ItemType[int Index] { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_ItemTypeName_System_Int32_"></a> ItemTypeName\[int\]

```csharp
string ItemTypeName[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_ItemVisible_System_Int32_"></a> ItemVisible\[int\]

```csharp
bool ItemVisible[int Index] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_ItemXMLProp_System_Int32_"></a> ItemXMLProp\[int\]

```csharp
IST_XMLPropPointer ItemXMLProp[int Index] { get; }
```

#### Property Value

 [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_AddItem_System_String_System_Guid_System_String_System_String_System_String_System_String_System_Boolean_STXMLPropTypes_IST_XMLPropPointer_"></a> AddItem\(string, Guid, string, string, string, string, bool, IST\_XMLPropPointer\)

```csharp
int AddItem(string ItemID, Guid ItemType, string ItemTypeName, string ItemCaption, string ItemHint, string ItemIconFile, bool AllowDoubleItems, IST_XMLPropPointer ItemXMLProp)
```

#### Parameters

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`ItemTypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemCaption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemHint` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemIconFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AllowDoubleItems` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ItemXMLProp` [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems_IndexOfItem_System_String_"></a> IndexOfItem\(string\)

```csharp
int IndexOfItem(string ItemID)
```

#### Parameters

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

