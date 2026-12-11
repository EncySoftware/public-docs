# <a id="CAMIPC_DotnetHelper_LibraryHelper"></a> Class LibraryHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcLibrary](CAMIPC.Libraries.ICamIpcLibrary.md)

```csharp
public static class LibraryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LibraryHelper](CAMIPC.DotnetHelper.LibraryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_LibraryHelper_FileName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcLibrary__"></a> FileName\(ComWrapper<ICamIpcLibrary\>\)

Full path of the library file

```csharp
public static string FileName(this ComWrapper<ICamIpcLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLibrary](CAMIPC.Libraries.ICamIpcLibrary.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_LibraryHelper_IsCurrent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcLibrary__"></a> IsCurrent\(ComWrapper<ICamIpcLibrary\>\)

Library is the current one of its kind: the one the library window opens

```csharp
public static bool IsCurrent(this ComWrapper<ICamIpcLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLibrary](CAMIPC.Libraries.ICamIpcLibrary.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_LibraryHelper_IsReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcLibrary__"></a> IsReadOnly\(ComWrapper<ICamIpcLibrary\>\)

Library is supplied with CAM (an example or a supplier library) and is not edited by the user

```csharp
public static bool IsReadOnly(this ComWrapper<ICamIpcLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLibrary](CAMIPC.Libraries.ICamIpcLibrary.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_LibraryHelper_Kind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcLibrary__"></a> Kind\(ComWrapper<ICamIpcLibrary\>\)

Kind of the library: the list of libraries it belongs to

```csharp
public static TCamApiLibraryKind Kind(this ComWrapper<ICamIpcLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLibrary](CAMIPC.Libraries.ICamIpcLibrary.md)\>

#### Returns

 [TCamApiLibraryKind](CAMAPI.Libraries.TCamApiLibraryKind.md)

### <a id="CAMIPC_DotnetHelper_LibraryHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcLibrary__"></a> Name\(ComWrapper<ICamIpcLibrary\>\)

Name of the library as the library window shows it

```csharp
public static string Name(this ComWrapper<ICamIpcLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLibrary](CAMIPC.Libraries.ICamIpcLibrary.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

