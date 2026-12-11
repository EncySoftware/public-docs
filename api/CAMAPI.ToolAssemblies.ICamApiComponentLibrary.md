# <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibrary"></a> Interface ICamApiComponentLibrary

Namespace: [CAMAPI.ToolAssemblies](CAMAPI.ToolAssemblies.md)  
Assembly: CAMAPI.ToolAssemblies.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F68C58D7-E6E3-4BF5-8CD7-825F79DC60EF")]
public interface ICamApiComponentLibrary
```

## Properties

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibrary_IsReadOnly"></a> IsReadOnly

```csharp
bool IsReadOnly { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibrary_Kind"></a> Kind

```csharp
TCamApiComponentLibraryKind Kind { get; }
```

#### Property Value

 [TCamApiComponentLibraryKind](CAMAPI.ToolAssemblies.TCamApiComponentLibraryKind.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibrary_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibrary_Path"></a> Path

```csharp
string Path { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibrary_GetComponent_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetComponent\(int, out TResultStatus\)

```csharp
ICamApiToolComponent GetComponent(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibrary_GetComponentsCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetComponentsCount\(out TResultStatus\)

```csharp
int GetComponentsCount(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibrary_ImportGTC_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ImportGTC\(string, out TResultStatus\)

```csharp
ICamApiToolComponentList ImportGTC(string FileName, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiToolComponentList](CAMAPI.ToolAssemblies.ICamApiToolComponentList.md)

