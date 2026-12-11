# <a id="SCADIPC_Model_IScadIpcBlockInstance"></a> Interface IScadIpcBlockInstance

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("69AAAF84-8801-5CB5-BC49-E05B89B5D21B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcBlockInstance
```

## Methods

### <a id="SCADIPC_Model_IScadIpcBlockInstance_GetDefinition_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDefinition\(ref TExecuteContext\)

```csharp
IScadIpcBlockDefinition GetDefinition(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)

### <a id="SCADIPC_Model_IScadIpcBlockInstance_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiBlockInstanceInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiBlockInstanceInfo](SCADAPI.Model.TScadApiBlockInstanceInfo.md)

### <a id="SCADIPC_Model_IScadIpcBlockInstance_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcBlockInstance_GetParameter_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetParameter\(int, ref TExecuteContext\)

```csharp
TScadApiBlockParameterInfo GetParameter(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiBlockParameterInfo](SCADAPI.Model.TScadApiBlockParameterInfo.md)

### <a id="SCADIPC_Model_IScadIpcBlockInstance_GetScale_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetScale\(ref TExecuteContext\)

```csharp
TScadApiBlockScale GetScale(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiBlockScale](SCADAPI.Model.TScadApiBlockScale.md)

### <a id="SCADIPC_Model_IScadIpcBlockInstance_IsParameterComputed_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> IsParameterComputed\(int, ref TExecuteContext\)

```csharp
bool IsParameterComputed(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_Model_IScadIpcBlockInstance_SetInsertPoint_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetInsertPoint\(double, double, ref TExecuteContext\)

```csharp
void SetInsertPoint(double InsertX, double InsertY, ref TExecuteContext ExecuteContext)
```

#### Parameters

`InsertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InsertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcBlockInstance_SetParameter_System_Int32_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetParameter\(int, string, ref TExecuteContext\)

```csharp
void SetParameter(int Index, string Expression, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Expression` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcBlockInstance_SetRotation_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRotation\(double, ref TExecuteContext\)

```csharp
void SetRotation(double Rotation, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcBlockInstance_SetScale_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetScale\(double, double, ref TExecuteContext\)

```csharp
void SetScale(double ScaleX, double ScaleY, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ScaleX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ScaleY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

