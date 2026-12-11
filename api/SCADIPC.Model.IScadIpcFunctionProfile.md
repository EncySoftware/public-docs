# <a id="SCADIPC_Model_IScadIpcFunctionProfile"></a> Interface IScadIpcFunctionProfile

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("35F611FC-0674-58FA-B62C-663BDF85F07C")]
public interface IScadIpcFunctionProfile
```

## Methods

### <a id="SCADIPC_Model_IScadIpcFunctionProfile_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiFunctionProfileInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiFunctionProfileInfo](SCADAPI.Model.TScadApiFunctionProfileInfo.md)

### <a id="SCADIPC_Model_IScadIpcFunctionProfile_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcFunctionProfile_GetPoint_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPoint\(int, ref TExecuteContext\)

```csharp
TST2DPoint GetPoint(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADIPC_Model_IScadIpcFunctionProfile_SetGeometry_System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetGeometry\(string, string, double, double, int, bool, double, double, double, ref TExecuteContext\)

```csharp
void SetGeometry(string ExpressionX, string ExpressionY, double ArgumentMinimum, double ArgumentMaximum, int Steps, bool Polar, double InsertX, double InsertY, double Rotation, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExpressionX` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExpressionY` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ArgumentMinimum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ArgumentMaximum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Steps` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Polar` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`InsertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InsertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

