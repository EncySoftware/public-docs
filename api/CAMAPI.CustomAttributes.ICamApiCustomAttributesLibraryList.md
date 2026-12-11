# <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList"></a> Interface ICamApiCustomAttributesLibraryList

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[Guid("0E8ECBAF-4786-4476-8373-0B32BE1C0AF0")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCustomAttributesLibraryList
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList_Lib_System_Int32_"></a> Lib\[int\]

```csharp
ICamApiCustomAttributesLibrary Lib[int Index] { get; }
```

#### Property Value

 [ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList_LibFileName_System_Int32_"></a> LibFileName\[int\]

```csharp
string LibFileName[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList_LibraryEnabled_System_Int32_"></a> LibraryEnabled\[int\]

```csharp
bool LibraryEnabled[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList_LibraryID_System_Int32_"></a> LibraryID\[int\]

```csharp
Guid LibraryID[int Index] { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList_AddLibrary_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary_"></a> AddLibrary\(ICamApiCustomAttributesLibrary\)

```csharp
int AddLibrary(ICamApiCustomAttributesLibrary Lib)
```

#### Parameters

`Lib` [ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList_IndexOfLibFileName_System_String_"></a> IndexOfLibFileName\(string\)

```csharp
int IndexOfLibFileName(string LibFileName)
```

#### Parameters

`LibFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList_IndexOfLibID_System_Guid_"></a> IndexOfLibID\(Guid\)

```csharp
int IndexOfLibID(Guid LibID)
```

#### Parameters

`LibID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList_MoveLibrary_System_Int32_System_Int32_"></a> MoveLibrary\(int, int\)

```csharp
bool MoveLibrary(int SrcIndex, int TargetIndex)
```

#### Parameters

`SrcIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`TargetIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList_RemoveLibrary_System_Int32_"></a> RemoveLibrary\(int\)

```csharp
bool RemoveLibrary(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

