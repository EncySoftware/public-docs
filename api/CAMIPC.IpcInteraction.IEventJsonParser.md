# <a id="CAMIPC_IpcInteraction_IEventJsonParser"></a> Interface IEventJsonParser

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("0A3206CB-C782-4056-9E35-FA7E00A75436")]
public interface IEventJsonParser
```

## Properties

### <a id="CAMIPC_IpcInteraction_IEventJsonParser_Ident"></a> Ident

```csharp
string Ident { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IEventJsonParser_InstanceId"></a> InstanceId

```csharp
string InstanceId { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IEventJsonParser_Params"></a> Params

```csharp
string Params { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IEventJsonParser_SenderIdent"></a> SenderIdent

```csharp
string SenderIdent { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_IpcInteraction_IEventJsonParser_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_IpcInteraction_IEventJsonParser_GetString_CAMAPI_ResultStatus_TResultStatus__"></a> GetString\(out TResultStatus\)

```csharp
string GetString(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IEventJsonParser_ReadString_System_String_"></a> ReadString\(string\)

```csharp
TResultStatus ReadString(string inputString)
```

#### Parameters

`inputString` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

