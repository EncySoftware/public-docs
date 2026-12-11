# <a id="AssemblyLoaderTypes_IAssemblyWrapper"></a> Interface IAssemblyWrapper

Namespace: [AssemblyLoaderTypes](AssemblyLoaderTypes.md)  
Assembly: AssemblyLoaderTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("CE7BAB0C-78F9-4F55-8733-13D17032B0E9")]
public interface IAssemblyWrapper
```

## Properties

### <a id="AssemblyLoaderTypes_IAssemblyWrapper_ManifestResourceName_System_Int32_"></a> ManifestResourceName\[int\]

```csharp
string ManifestResourceName[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="AssemblyLoaderTypes_IAssemblyWrapper_ManifestResourceNamesCount"></a> ManifestResourceNamesCount

```csharp
int ManifestResourceNamesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="AssemblyLoaderTypes_IAssemblyWrapper_CollectGarbage"></a> CollectGarbage\(\)

```csharp
void CollectGarbage()
```

### <a id="AssemblyLoaderTypes_IAssemblyWrapper_CreateInstance_System_String_System_Boolean_"></a> CreateInstance\(string, bool\)

```csharp
IDotNetObjectWrapper CreateInstance(string typeName, bool ignoreCase)
```

#### Parameters

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreCase` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [IDotNetObjectWrapper](AssemblyLoaderTypes.IDotNetObjectWrapper.md)

### <a id="AssemblyLoaderTypes_IAssemblyWrapper_GetAssembly_AssemblyLoaderTypes_ISystemType_"></a> GetAssembly\(ISystemType\)

```csharp
IAssemblyWrapper GetAssembly(ISystemType typeName)
```

#### Parameters

`typeName` [ISystemType](AssemblyLoaderTypes.ISystemType.md)

#### Returns

 [IAssemblyWrapper](AssemblyLoaderTypes.IAssemblyWrapper.md)

### <a id="AssemblyLoaderTypes_IAssemblyWrapper_GetManifestResourceStream_System_String_"></a> GetManifestResourceStream\(string\)

```csharp
IStream GetManifestResourceStream(string name)
```

#### Parameters

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IStream](AssemblyLoaderTypes.IStream.md)

### <a id="AssemblyLoaderTypes_IAssemblyWrapper_GetType_System_String_"></a> GetType\(string\)

```csharp
ISystemType GetType(string name)
```

#### Parameters

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ISystemType](AssemblyLoaderTypes.ISystemType.md)

