# <a id="CAMIPC_IpcInteraction_IJsonParser"></a> Interface IJsonParser

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("0B6F2B1E-3B0A-4B0E-8B0A-5B6B6B2B6B6B")]
public interface IJsonParser
```

## Methods

### <a id="CAMIPC_IpcInteraction_IJsonParser_BuildResponseString_System_Int32_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> BuildResponseString\(int, string, string, out TResultStatus\)

```csharp
string BuildResponseString(int Id, string stringResult, string stringError, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`stringResult` [string](https://learn.microsoft.com/dotnet/api/system.string)

`stringError` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IJsonParser_CreateEventParser"></a> CreateEventParser\(\)

```csharp
IEventJsonParser CreateEventParser()
```

#### Returns

 [IEventJsonParser](CAMIPC.IpcInteraction.IEventJsonParser.md)

### <a id="CAMIPC_IpcInteraction_IJsonParser_CreateRequestParser"></a> CreateRequestParser\(\)

```csharp
IRequestJsonParser CreateRequestParser()
```

#### Returns

 [IRequestJsonParser](CAMIPC.IpcInteraction.IRequestJsonParser.md)

### <a id="CAMIPC_IpcInteraction_IJsonParser_CreateResponseParser"></a> CreateResponseParser\(\)

```csharp
IResponseJsonParser CreateResponseParser()
```

#### Returns

 [IResponseJsonParser](CAMIPC.IpcInteraction.IResponseJsonParser.md)

