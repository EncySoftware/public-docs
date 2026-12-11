# <a id="CAMIPC_IpcInteraction_IResponseJsonParser"></a> Interface IResponseJsonParser

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("619BC02D-AFDD-4566-AD9B-F746FBA751A8")]
public interface IResponseJsonParser
```

## Properties

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_Id"></a> Id

```csharp
int Id { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_ValueError"></a> ValueError

```csharp
string ValueError { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_ValueResult"></a> ValueResult

```csharp
string ValueResult { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_error"></a> error

```csharp
string error { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_result"></a> result

```csharp
string result { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_GetString_CAMAPI_ResultStatus_TResultStatus__"></a> GetString\(out TResultStatus\)

```csharp
string GetString(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_HasError"></a> HasError\(\)

```csharp
bool HasError()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_ReadString_System_String_"></a> ReadString\(string\)

```csharp
TResultStatus ReadString(string inputString)
```

#### Parameters

`inputString` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_SetError_System_String_"></a> SetError\(string\)

```csharp
void SetError(string error)
```

#### Parameters

`error` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_SetId_System_Int32_"></a> SetId\(int\)

```csharp
void SetId(int Id)
```

#### Parameters

`Id` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IResponseJsonParser_SetResult_System_String_"></a> SetResult\(string\)

```csharp
void SetResult(string result)
```

#### Parameters

`result` [string](https://learn.microsoft.com/dotnet/api/system.string)

