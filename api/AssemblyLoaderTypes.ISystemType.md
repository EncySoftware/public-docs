# <a id="AssemblyLoaderTypes_ISystemType"></a> Interface ISystemType

Namespace: [AssemblyLoaderTypes](AssemblyLoaderTypes.md)  
Assembly: AssemblyLoaderTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("81F303D7-B5B4-461F-A6D4-451D68C26F25")]
public interface ISystemType
```

## Properties

### <a id="AssemblyLoaderTypes_ISystemType_FullName"></a> FullName

```csharp
string FullName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="AssemblyLoaderTypes_ISystemType_GetMethod_System_String_"></a> GetMethod\(string\)

```csharp
IMethodInfo GetMethod(string name)
```

#### Parameters

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IMethodInfo](AssemblyLoaderTypes.IMethodInfo.md)

