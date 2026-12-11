# <a id="CAMAPI_Extensions_IExtensionLibraryLoader"></a> Interface IExtensionLibraryLoader

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("958691D1-B758-4C3F-87D0-26D3C7BBEEBD")]
public interface IExtensionLibraryLoader
```

## Methods

### <a id="CAMAPI_Extensions_IExtensionLibraryLoader_ClearReferences_System_String_"></a> ClearReferences\(string\)

```csharp
void ClearReferences(string LibraryPath)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryLoader_IsLibraryLoaded_System_String_"></a> IsLibraryLoaded\(string\)

```csharp
bool IsLibraryLoaded(string LibraryPath)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionLibraryLoader_Load_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Load\(string, out TResultStatus\)

```csharp
IExtensionFactory Load(string LibraryPath, out TResultStatus ret)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtensionFactory](CAMAPI.Extensions.IExtensionFactory.md)

### <a id="CAMAPI_Extensions_IExtensionLibraryLoader_Unload_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Unload\(string, out TResultStatus\)

```csharp
void Unload(string LibraryPath, out TResultStatus ret)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

