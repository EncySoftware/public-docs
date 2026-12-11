# <a id="CAMAPI_DotnetHelper_LibraryHelper"></a> Class LibraryHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiLibrary](CAMAPI.Libraries.ICamApiLibrary.md)

```csharp
public static class LibraryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LibraryHelper](CAMAPI.DotnetHelper.LibraryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LibraryHelper_FileName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiLibrary__"></a> FileName\(ComWrapper<ICamApiLibrary\>\)

Full path of the library file

```csharp
public static string FileName(this ComWrapper<ICamApiLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLibrary](CAMAPI.Libraries.ICamApiLibrary.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_LibraryHelper_IsCurrent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiLibrary__"></a> IsCurrent\(ComWrapper<ICamApiLibrary\>\)

Library is the current one of its kind: the one the library window opens

```csharp
public static bool IsCurrent(this ComWrapper<ICamApiLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLibrary](CAMAPI.Libraries.ICamApiLibrary.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_LibraryHelper_IsReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiLibrary__"></a> IsReadOnly\(ComWrapper<ICamApiLibrary\>\)

Library is supplied with CAM (an example or a supplier library) and is not edited by the user

```csharp
public static bool IsReadOnly(this ComWrapper<ICamApiLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLibrary](CAMAPI.Libraries.ICamApiLibrary.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_LibraryHelper_Kind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiLibrary__"></a> Kind\(ComWrapper<ICamApiLibrary\>\)

Kind of the library: the list of libraries it belongs to

```csharp
public static TCamApiLibraryKind Kind(this ComWrapper<ICamApiLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLibrary](CAMAPI.Libraries.ICamApiLibrary.md)\>

#### Returns

 [TCamApiLibraryKind](CAMAPI.Libraries.TCamApiLibraryKind.md)

### <a id="CAMAPI_DotnetHelper_LibraryHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiLibrary__"></a> Name\(ComWrapper<ICamApiLibrary\>\)

Name of the library as the library window shows it

```csharp
public static string Name(this ComWrapper<ICamApiLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLibrary](CAMAPI.Libraries.ICamApiLibrary.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

