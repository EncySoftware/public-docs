# <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper"></a> Class CustomAttributesLibraryListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)

```csharp
public static class CustomAttributesLibraryListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesLibraryListHelper](CAMAPI.DotnetHelper.CustomAttributesLibraryListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_AddLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary_"></a> AddLibrary\(ComWrapper<ICamApiCustomAttributesLibraryList\>, ICamApiCustomAttributesLibrary\)

Add library to the list.

```csharp
public static int AddLibrary(this ComWrapper<ICamApiCustomAttributesLibraryList> libs, ICamApiCustomAttributesLibrary lib)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

`lib` [ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__"></a> Count\(ComWrapper<ICamApiCustomAttributesLibraryList\>\)

Count of libraries in the list.

```csharp
public static int Count(this ComWrapper<ICamApiCustomAttributesLibraryList> libs)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_IndexOfLibFileName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__System_String_"></a> IndexOfLibFileName\(ComWrapper<ICamApiCustomAttributesLibraryList\>, string\)

Find index of library in the list by its full file path.

```csharp
public static int IndexOfLibFileName(this ComWrapper<ICamApiCustomAttributesLibraryList> libs, string libFileName)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

`libFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_IndexOfLibID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__System_Guid_"></a> IndexOfLibID\(ComWrapper<ICamApiCustomAttributesLibraryList\>, Guid\)

Find index of library in the list by its ID.

```csharp
public static int IndexOfLibID(this ComWrapper<ICamApiCustomAttributesLibraryList> libs, Guid libID)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

`libID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_Lib_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__System_Int32_"></a> Lib\(ComWrapper<ICamApiCustomAttributesLibraryList\>, int\)

Library by index.

```csharp
public static ComWrapper<ICamApiCustomAttributesLibrary> Lib(this ComWrapper<ICamApiCustomAttributesLibraryList> libs, int index)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_LibFileName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__System_Int32_"></a> LibFileName\(ComWrapper<ICamApiCustomAttributesLibraryList\>, int\)

Full path to the file of the library with given index.

```csharp
public static string LibFileName(this ComWrapper<ICamApiCustomAttributesLibraryList> libs, int index)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_LibraryEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__System_Int32_"></a> LibraryEnabled\(ComWrapper<ICamApiCustomAttributesLibraryList\>, int\)

Enability of the library with given index.

```csharp
public static bool LibraryEnabled(this ComWrapper<ICamApiCustomAttributesLibraryList> libs, int index)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_LibraryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__System_Int32_"></a> LibraryID\(ComWrapper<ICamApiCustomAttributesLibraryList\>, int\)

ID of the library with given index.

```csharp
public static Guid LibraryID(this ComWrapper<ICamApiCustomAttributesLibraryList> libs, int index)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_MoveLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__System_Int32_System_Int32_"></a> MoveLibrary\(ComWrapper<ICamApiCustomAttributesLibraryList\>, int, int\)

Move library from SrcIndex to TargetIndex in the list.

```csharp
public static bool MoveLibrary(this ComWrapper<ICamApiCustomAttributesLibraryList> libs, int srcIndex, int targetIndex)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

`srcIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`targetIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_RemoveLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__System_Int32_"></a> RemoveLibrary\(ComWrapper<ICamApiCustomAttributesLibraryList\>, int\)

Remove library from the list.

```csharp
public static bool RemoveLibrary(this ComWrapper<ICamApiCustomAttributesLibraryList> libs, int index)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryListHelper_SetLibraryEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibraryList__System_Int32_System_Boolean_"></a> SetLibraryEnabled\(ComWrapper<ICamApiCustomAttributesLibraryList\>, int, bool\)

Enability of the library with given index.

```csharp
public static void SetLibraryEnabled(this ComWrapper<ICamApiCustomAttributesLibraryList> libs, int index, bool value)
```

#### Parameters

`libs` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

