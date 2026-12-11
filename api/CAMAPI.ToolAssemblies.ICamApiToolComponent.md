# <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent"></a> Interface ICamApiToolComponent

Namespace: [CAMAPI.ToolAssemblies](CAMAPI.ToolAssemblies.md)  
Assembly: CAMAPI.ToolAssemblies.dll  

```csharp
[Guid("F9D5A590-8687-4ED1-9019-E03F230BCF1C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiToolComponent
```

## Properties

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_ID"></a> ID

```csharp
string ID { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_LibraryPath"></a> LibraryPath

```csharp
string LibraryPath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_GetCaption_CAMAPI_ResultStatus_TResultStatus__"></a> GetCaption\(out TResultStatus\)

```csharp
string GetCaption(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_GetDiameter_CAMAPI_ResultStatus_TResultStatus__"></a> GetDiameter\(out TResultStatus\)

```csharp
double GetDiameter(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_GetKind_CAMAPI_ResultStatus_TResultStatus__"></a> GetKind\(out TResultStatus\)

```csharp
TCamApiToolComponentKind GetKind(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiToolComponentKind](CAMAPI.ToolAssemblies.TCamApiToolComponentKind.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_GetOverhang_CAMAPI_ResultStatus_TResultStatus__"></a> GetOverhang\(out TResultStatus\)

```csharp
double GetOverhang(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_GetParameter_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetParameter\(string, out TResultStatus\)

```csharp
double GetParameter(string Key, out TResultStatus ResultStatus)
```

#### Parameters

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_GetParameters_CAMAPI_ResultStatus_TResultStatus__"></a> GetParameters\(out TResultStatus\)

```csharp
IListString GetParameters(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_GetPlugCode_CAMAPI_ResultStatus_TResultStatus__"></a> GetPlugCode\(out TResultStatus\)

```csharp
string GetPlugCode(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_GetToolType_CAMAPI_ResultStatus_TResultStatus__"></a> GetToolType\(out TResultStatus\)

```csharp
string GetToolType(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolComponent_GetWorkingLength_CAMAPI_ResultStatus_TResultStatus__"></a> GetWorkingLength\(out TResultStatus\)

```csharp
double GetWorkingLength(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

