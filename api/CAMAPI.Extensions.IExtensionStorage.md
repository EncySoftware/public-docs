# <a id="CAMAPI_Extensions_IExtensionStorage"></a> Interface IExtensionStorage

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("48AC7EF6-EDE1-467F-88FB-AA791C532254")]
public interface IExtensionStorage
```

## Properties

### <a id="CAMAPI_Extensions_IExtensionStorage_Path"></a> Path

```csharp
string Path { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionStorage_StorageType"></a> StorageType

```csharp
TStorageType StorageType { get; set; }
```

#### Property Value

 [TStorageType](CAMAPI.Extensions.TStorageType.md)

## Methods

### <a id="CAMAPI_Extensions_IExtensionStorage_GetExtensionDisabled_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionDisabled\(string, out TResultStatus\)

```csharp
bool GetExtensionDisabled(string ExtensionIdent, out TResultStatus ret)
```

#### Parameters

`ExtensionIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionStorage_GetExtensionFieldInherited_System_String_CAMAPI_Extensions_TStorageField_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionFieldInherited\(string, TStorageField, out TResultStatus\)

```csharp
bool GetExtensionFieldInherited(string ExtensionIdent, TStorageField field, out TResultStatus ret)
```

#### Parameters

`ExtensionIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionStorage_GetExtensionPriority_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionPriority\(string, out TResultStatus\)

```csharp
int GetExtensionPriority(string ExtensionIdent, out TResultStatus ret)
```

#### Parameters

`ExtensionIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_IExtensionStorage_GetExtensions_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensions\(string, out TResultStatus\)

```csharp
IListString GetExtensions(string LibraryIdent, out TResultStatus ret)
```

#### Parameters

`LibraryIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Extensions_IExtensionStorage_GetLibraries_CAMAPI_ResultStatus_TResultStatus__"></a> GetLibraries\(out TResultStatus\)

```csharp
IListString GetLibraries(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Extensions_IExtensionStorage_GetLibraryDisabled_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetLibraryDisabled\(string, out TResultStatus\)

```csharp
bool GetLibraryDisabled(string LibraryIdent, out TResultStatus ret)
```

#### Parameters

`LibraryIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionStorage_GetLibraryFieldInherited_System_String_CAMAPI_Extensions_TStorageField_CAMAPI_ResultStatus_TResultStatus__"></a> GetLibraryFieldInherited\(string, TStorageField, out TResultStatus\)

```csharp
bool GetLibraryFieldInherited(string LibraryIdent, TStorageField field, out TResultStatus ret)
```

#### Parameters

`LibraryIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionStorage_Read_CAMAPI_ResultStatus_TResultStatus__"></a> Read\(out TResultStatus\)

```csharp
void Read(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionStorage_RegisterLibrary_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterLibrary\(string, out TResultStatus\)

```csharp
void RegisterLibrary(string LibraryIdent, out TResultStatus ret)
```

#### Parameters

`LibraryIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionStorage_Save_CAMAPI_ResultStatus_TResultStatus__"></a> Save\(out TResultStatus\)

```csharp
void Save(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionStorage_SetExtensionDisabled_System_String_System_String_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetExtensionDisabled\(string, string, bool, out TResultStatus\)

```csharp
void SetExtensionDisabled(string LibraryIdent, string ExtensionIdent, bool Disabled, out TResultStatus ret)
```

#### Parameters

`LibraryIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExtensionIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Disabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionStorage_SetExtensionFieldInherited_System_String_CAMAPI_Extensions_TStorageField_CAMAPI_ResultStatus_TResultStatus__"></a> SetExtensionFieldInherited\(string, TStorageField, out TResultStatus\)

```csharp
void SetExtensionFieldInherited(string ExtensionIdent, TStorageField field, out TResultStatus ret)
```

#### Parameters

`ExtensionIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionStorage_SetExtensionPriority_System_String_System_String_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetExtensionPriority\(string, string, int, out TResultStatus\)

```csharp
void SetExtensionPriority(string LibraryIdent, string ExtensionIdent, int Priority, out TResultStatus ret)
```

#### Parameters

`LibraryIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExtensionIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Priority` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionStorage_SetLibraryDisabled_System_String_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetLibraryDisabled\(string, bool, out TResultStatus\)

```csharp
void SetLibraryDisabled(string LibraryIdent, bool Disabled, out TResultStatus ret)
```

#### Parameters

`LibraryIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Disabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionStorage_SetLibraryFieldInherited_System_String_CAMAPI_Extensions_TStorageField_CAMAPI_ResultStatus_TResultStatus__"></a> SetLibraryFieldInherited\(string, TStorageField, out TResultStatus\)

```csharp
void SetLibraryFieldInherited(string LibraryIdent, TStorageField field, out TResultStatus ret)
```

#### Parameters

`LibraryIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionStorage_UnRegisterLibrary_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnRegisterLibrary\(string, out TResultStatus\)

```csharp
void UnRegisterLibrary(string LibraryIdent, out TResultStatus ret)
```

#### Parameters

`LibraryIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

