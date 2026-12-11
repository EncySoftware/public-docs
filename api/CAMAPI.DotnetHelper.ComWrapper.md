# <a id="CAMAPI_DotnetHelper_ComWrapper"></a> Class ComWrapper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Static type to simplify the creation of [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md){T} instances.

```csharp
public static class ComWrapper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ComWrapper](CAMAPI.DotnetHelper.ComWrapper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ComWrapper_Adopt__1___0_"></a> Adopt<T\>\(T?\)

Wraps an object received from a COM call or as a callback parameter and releases its RCW,
so the object lives exactly as long as the wrapper. The passed object must not be used afterwards

```csharp
public static ComWrapper<T> Adopt<T>(T? comObject)
```

#### Parameters

`comObject` T?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

#### Type Parameters

`T` 

### <a id="CAMAPI_DotnetHelper_ComWrapper_Create__1___0_"></a> Create<T\>\(T?\)

Simply creates a new instance of a wrapping object for a T type object.

```csharp
public static ComWrapper<T> Create<T>(T? wrappingInterface) where T : class
```

#### Parameters

`wrappingInterface` T?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

#### Type Parameters

`T` 

### <a id="CAMAPI_DotnetHelper_ComWrapper_GetInstancePtrFromObject_System_Object_"></a> GetInstancePtrFromObject\(object\)

Public helper method to instance pointer for COM-object depending on platform

```csharp
public static nint GetInstancePtrFromObject(object obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="CAMAPI_DotnetHelper_ComWrapper_GetObjectFromInstancePtr__1_System_IntPtr_"></a> GetObjectFromInstancePtr<T\>\(nint\)

Public helper method to get object from instance pointer depending on platform

```csharp
public static T? GetObjectFromInstancePtr<T>(nint instancePtr)
```

#### Parameters

`instancePtr` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

#### Returns

 T?

#### Type Parameters

`T` 

### <a id="CAMAPI_DotnetHelper_ComWrapper_GetUniqueObjectFromInstancePtr__1_System_IntPtr_"></a> GetUniqueObjectFromInstancePtr<T\>\(nint\)

Public helper method to get Unique COM-object on Windows only

```csharp
public static T? GetUniqueObjectFromInstancePtr<T>(nint objPointer)
```

#### Parameters

`objPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

#### Returns

 T?

#### Type Parameters

`T` 

