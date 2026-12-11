# <a id="CAMAPI_DotnetHelper_LibrariesHelper"></a> Class LibrariesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiLibraries](CAMAPI.Libraries.ICamApiLibraries.md) — the libraries of CAM

```csharp
public static class LibrariesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LibrariesHelper](CAMAPI.DotnetHelper.LibrariesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LibrariesHelper_EnumerateLibraries_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiLibraries__CAMAPI_Libraries_TCamApiLibraryKind_"></a> EnumerateLibraries\(ComWrapper<ICamApiLibraries\>, TCamApiLibraryKind\)

Enumerate the libraries of the list of the kind: the libraries of the folder of the kind and the libraries the
user added from other folders. Throws on error. Each wrapper is disposed on the next step of the enumeration:
use it inside the loop, a wrapper kept after it (ToList) holds a released object

```csharp
public static IEnumerable<ComWrapper<ICamApiLibrary>> EnumerateLibraries(this ComWrapper<ICamApiLibraries> librariesCom, TCamApiLibraryKind kind)
```

#### Parameters

`librariesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLibraries](CAMAPI.Libraries.ICamApiLibraries.md)\>

`kind` [TCamApiLibraryKind](CAMAPI.Libraries.TCamApiLibraryKind.md)

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLibrary](CAMAPI.Libraries.ICamApiLibrary.md)\>\>

### <a id="CAMAPI_DotnetHelper_LibrariesHelper_GetSingleton"></a> GetSingleton\(\)

[Libraries](CAMAPI.Libraries.md) of CAM: one object per CAM over the lists of libraries of all kinds

```csharp
public static ComWrapper<ICamApiLibraries> GetSingleton()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLibraries](CAMAPI.Libraries.ICamApiLibraries.md)\>

