# <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibraryInfo"></a> Interface ICamApiComponentLibraryInfo

Namespace: [CAMAPI.ToolAssemblies](CAMAPI.ToolAssemblies.md)  
Assembly: CAMAPI.ToolAssemblies.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("BA8FB325-0ADB-4727-85B1-E6B1A6D3F3F8")]
public interface ICamApiComponentLibraryInfo
```

## Properties

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibraryInfo_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibraryInfo_Path"></a> Path

```csharp
string Path { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibraryInfo_GetEnabled_CAMAPI_ResultStatus_TResultStatus__"></a> GetEnabled\(out TResultStatus\)

```csharp
bool GetEnabled(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibraryInfo_Open_CAMAPI_ResultStatus_TResultStatus__"></a> Open\(out TResultStatus\)

```csharp
ICamApiComponentLibrary Open(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiComponentLibrary](CAMAPI.ToolAssemblies.ICamApiComponentLibrary.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibraryInfo_SetEnabled_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetEnabled\(bool, out TResultStatus\)

```csharp
void SetEnabled(bool Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

