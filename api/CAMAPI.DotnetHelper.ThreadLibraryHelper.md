# <a id="CAMAPI_DotnetHelper_ThreadLibraryHelper"></a> Class ThreadLibraryHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiThreadLibrary](CAMAPI.Libraries.ICamApiThreadLibrary.md)

```csharp
public static class ThreadLibraryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ThreadLibraryHelper](CAMAPI.DotnetHelper.ThreadLibraryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ThreadLibraryHelper_AsThreadLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiLibrary__"></a> AsThreadLibrary\(ComWrapper<ICamApiLibrary\>\)

Thread library of a library of kind clkThreads; null for a library of another kind

```csharp
public static ComWrapper<ICamApiThreadLibrary> AsThreadLibrary(this ComWrapper<ICamApiLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLibrary](CAMAPI.Libraries.ICamApiLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThreadLibrary](CAMAPI.Libraries.ICamApiThreadLibrary.md)\>

### <a id="CAMAPI_DotnetHelper_ThreadLibraryHelper_EnumerateThreads_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThreadLibrary__"></a> EnumerateThreads\(ComWrapper<ICamApiThreadLibrary\>\)

Enumerate the threads of the library in the order of the file, as CAM keeps the library in memory: with the
unsaved edits of the thread library window. Throws on error. Each wrapper is disposed on the next step of the
enumeration: use it inside the loop, a wrapper kept after it (ToList) holds a released object

```csharp
public static IEnumerable<ComWrapper<ICamApiThread>> EnumerateThreads(this ComWrapper<ICamApiThreadLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThreadLibrary](CAMAPI.Libraries.ICamApiThreadLibrary.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>\>

