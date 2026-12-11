# <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray"></a> Interface ICamIpcXmlPropArray

Namespace: [CAMIPC.XmlProp](CAMIPC.XmlProp.md)  
Assembly: CAMIPC.XmlProp.dll  

```csharp
[Guid("C1AA8CDE-A094-4186-B4EC-F44CE7EF4308")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcXmlPropArray
```

## Properties

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray_TopItem"></a> TopItem

```csharp
int TopItem { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray_Itm_System_Int32_"></a> this\[int\]

```csharp
ICamIpcXmlPropPointer this[int Index] { get; }
```

#### Property Value

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

## Methods

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray_AddItem_CAMIPC_XmlProp_ICamIpcXmlPropPointer_"></a> AddItem\(ICamIpcXmlPropPointer\)

```csharp
int AddItem(ICamIpcXmlPropPointer Itm)
```

#### Parameters

`Itm` [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray_CreateNewItem_System_String_"></a> CreateNewItem\(string\)

```csharp
ICamIpcXmlPropPointer CreateNewItem(string ID)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray_Delete_System_Int32_"></a> Delete\(int\)

```csharp
void Delete(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray_ExtractItem_System_Int32_"></a> ExtractItem\(int\)

```csharp
ICamIpcXmlPropPointer ExtractItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray_IndexOf_CAMIPC_XmlProp_ICamIpcXmlPropPointer_"></a> IndexOf\(ICamIpcXmlPropPointer\)

```csharp
int IndexOf(ICamIpcXmlPropPointer Itm)
```

#### Parameters

`Itm` [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropArray_Insert_CAMIPC_XmlProp_ICamIpcXmlPropPointer_System_Int32_"></a> Insert\(ICamIpcXmlPropPointer, int\)

```csharp
void Insert(ICamIpcXmlPropPointer Itm, int Index)
```

#### Parameters

`Itm` [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

