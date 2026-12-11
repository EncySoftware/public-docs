# <a id="CAMHelper_NativeLibUtils_NativeLibLoader"></a> Class NativeLibLoader

Namespace: [CAMHelper.NativeLibUtils](CAMHelper.NativeLibUtils.md)  
Assembly: NativeLibUtils.dll  

```csharp
public static class NativeLibLoader
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NativeLibLoader](CAMHelper.NativeLibUtils.NativeLibLoader.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_CallLibFunc__1_System_IntPtr_System_String_CAMHelper_NativeLibUtils_NativeLibLoader_ProcCaller___0__"></a> CallLibFunc<delegateT\>\(nint, string, ProcCaller<delegateT\>\)

```csharp
public static bool CallLibFunc<delegateT>(nint dllHandle, string funcName, NativeLibLoader.ProcCaller<delegateT> caller) where delegateT : class
```

#### Parameters

`dllHandle` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`funcName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`caller` [NativeLibLoader](CAMHelper.NativeLibUtils.NativeLibLoader.md).[ProcCaller](CAMHelper.NativeLibUtils.NativeLibLoader.ProcCaller\-1.md)<delegateT\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Type Parameters

`delegateT` 

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_CallLibFunc__1_System_String_System_String_CAMHelper_NativeLibUtils_NativeLibLoader_ProcCaller___0__"></a> CallLibFunc<delegateT\>\(string, string, ProcCaller<delegateT\>\)

```csharp
public static bool CallLibFunc<delegateT>(string libName, string funcName, NativeLibLoader.ProcCaller<delegateT> caller) where delegateT : class
```

#### Parameters

`libName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`funcName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`caller` [NativeLibLoader](CAMHelper.NativeLibUtils.NativeLibLoader.md).[ProcCaller](CAMHelper.NativeLibUtils.NativeLibLoader.ProcCaller\-1.md)<delegateT\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Type Parameters

`delegateT` 

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_CreateComObject__2_System_String_System_String_System_IntPtr__System_IntPtr__"></a> CreateComObject<T, TD\>\(string, string, out nint, out nint\)

Create COM object from export DLL function which returns pointer to object

```csharp
public static T? CreateComObject<T, TD>(string dllPath, string functionName, out nint objectPointer, out nint dllPointer) where T : class where TD : Delegate
```

#### Parameters

`dllPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path do native DLL with export function

`functionName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Calling function

`objectPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to created object, so it could be released later

`dllPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to DLL, so it could be free later

#### Returns

 T?

#### Type Parameters

`T` 

Interface of returning object

`TD` 

Delegate to method which will be called inside DLL and return pointer to object

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_CreateComObject__1_System_IntPtr_System_IntPtr_"></a> CreateComObject<T\>\(nint, nint\)

Create managed object from raw COM instance pointer

```csharp
public static T? CreateComObject<T>(nint comPointer, nint dllPointer)
```

#### Parameters

`comPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Raw COM instance pointer

`dllPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to DLL to fetch CWrapper from (unused on Windows)

#### Returns

 T?

#### Type Parameters

`T` 

Type of returning object

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_CreateComObjectWithParams__2_System_String_System_String_System_Object___System_IntPtr__System_IntPtr__"></a> CreateComObjectWithParams<T, TD\>\(string, string, object?\[\]?, out nint, out nint\)

Create COM object from export DLL function which returns pointer to object

```csharp
public static T? CreateComObjectWithParams<T, TD>(string dllPath, string functionName, object?[]? args, out nint objectPointer, out nint dllPointer) where T : class where TD : Delegate
```

#### Parameters

`dllPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path do native DLL with export function

`functionName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Calling function

`args` [object](https://learn.microsoft.com/dotnet/api/system.object)?\[\]?

Arguments to be provided in delegate method

`objectPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to created object, so it could be released later

`dllPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to DLL, so it could be free later

#### Returns

 T?

#### Type Parameters

`T` 

Interface of returning object

`TD` 

Delegate to method which will be called inside DLL and return pointer to object

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_FreeDll_System_IntPtr_"></a> FreeDll\(nint\)

```csharp
public static void FreeDll(nint handle)
```

#### Parameters

`handle` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_FreeDll_System_Object_System_IntPtr_System_IntPtr_"></a> FreeDll\(object?, nint, nint\)

Free DLL after it was called to create COM object

```csharp
public static void FreeDll(object? comObject, nint objectPointer, nint dllPointer)
```

#### Parameters

`comObject` [object](https://learn.microsoft.com/dotnet/api/system.object)?

Created object

`objectPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to created object

`dllPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to destroying DLL

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_GetComInstance_System_Object_"></a> GetComInstance\(object\)

```csharp
public static nint GetComInstance(object obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_GetComObject__1_System_IntPtr_"></a> GetComObject<T\>\(nint\)

```csharp
public static T GetComObject<T>(nint comPointer)
```

#### Parameters

`comPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

#### Returns

 T

#### Type Parameters

`T` 

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_GetDelegate__1_System_IntPtr_System_String_"></a> GetDelegate<T\>\(nint, string\)

```csharp
public static T? GetDelegate<T>(nint dllHandle, string procName) where T : Delegate
```

#### Parameters

`dllHandle` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`procName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 T?

#### Type Parameters

`T` 

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_GetLibHandle_System_String_"></a> GetLibHandle\(string\)

```csharp
public static nint GetLibHandle(string LibName)
```

#### Parameters

`LibName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_GetProc__1_System_IntPtr_System_String_"></a> GetProc<delegateT\>\(nint, string\)

```csharp
public static delegateT GetProc<delegateT>(nint dllHandle, string procName) where delegateT : class
```

#### Parameters

`dllHandle` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`procName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 delegateT

#### Type Parameters

`delegateT` 

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_GetResStringFromDll_System_IntPtr_System_Int32_"></a> GetResStringFromDll\(nint, int\)

```csharp
public static string GetResStringFromDll(nint dll, int strid)
```

#### Parameters

`dll` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`strid` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_LoadDll_System_String_"></a> LoadDll\(string\)

```csharp
public static nint LoadDll(string libName)
```

#### Parameters

`libName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_LoadDll_System_String_System_Int32__"></a> LoadDll\(string, out int\)

```csharp
public static nint LoadDll(string libName, out int errorCode)
```

#### Parameters

`libName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`errorCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_LoadDllAsData_System_String_System_Int32__"></a> LoadDllAsData\(string, out int\)

```csharp
public static nint LoadDllAsData(string libName, out int errorCode)
```

#### Parameters

`libName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`errorCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="CAMHelper_NativeLibUtils_NativeLibLoader_LoadDllAsData_System_String_"></a> LoadDllAsData\(string\)

```csharp
public static nint LoadDllAsData(string libName)
```

#### Parameters

`libName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

