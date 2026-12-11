# <a id="CAMIPC_IpcInteraction_IRequestJsonParser"></a> Interface IRequestJsonParser

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9880F1CC-27FA-4BFF-818A-44F88198CAB4")]
public interface IRequestJsonParser
```

## Properties

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_Id"></a> Id

```csharp
int Id { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_InstanceId"></a> InstanceId

```csharp
string InstanceId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_Method"></a> Method

```csharp
string Method { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_Params"></a> Params

```csharp
string Params { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_SenderIdent"></a> SenderIdent

```csharp
string SenderIdent { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_TargetPid"></a> TargetPid

```csharp
int TargetPid { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_ThreadHandle"></a> ThreadHandle

```csharp
int ThreadHandle { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_ValueMethod"></a> ValueMethod

```csharp
string ValueMethod { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_ValueMethodIsAsync"></a> ValueMethodIsAsync

```csharp
bool ValueMethodIsAsync { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_GetString_CAMAPI_ResultStatus_TResultStatus__"></a> GetString\(out TResultStatus\)

```csharp
string GetString(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_ReadString_System_String_"></a> ReadString\(string\)

```csharp
TResultStatus ReadString(string inputString)
```

#### Parameters

`inputString` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_SetId_System_Int32_"></a> SetId\(int\)

```csharp
void SetId(int Id)
```

#### Parameters

`Id` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_SetInstanceId_System_String_"></a> SetInstanceId\(string\)

```csharp
void SetInstanceId(string InstanceId)
```

#### Parameters

`InstanceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_SetMethod_System_String_"></a> SetMethod\(string\)

```csharp
void SetMethod(string Method)
```

#### Parameters

`Method` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_SetParams_System_String_"></a> SetParams\(string\)

```csharp
void SetParams(string Params)
```

#### Parameters

`Params` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_SetSenderIdent_System_String_"></a> SetSenderIdent\(string\)

```csharp
void SetSenderIdent(string SenderIdent)
```

#### Parameters

`SenderIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_SetTargetPid_System_Int32_"></a> SetTargetPid\(int\)

```csharp
void SetTargetPid(int TargetPid)
```

#### Parameters

`TargetPid` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IRequestJsonParser_SetThreadHandle_System_Int32_"></a> SetThreadHandle\(int\)

```csharp
void SetThreadHandle(int ThreadHandle)
```

#### Parameters

`ThreadHandle` [int](https://learn.microsoft.com/dotnet/api/system.int32)

