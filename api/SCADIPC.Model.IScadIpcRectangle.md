# <a id="SCADIPC_Model_IScadIpcRectangle"></a> Interface IScadIpcRectangle

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("CA5808BE-F067-5CB0-B6E0-37D9717B2E23")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcRectangle
```

## Methods

### <a id="SCADIPC_Model_IScadIpcRectangle_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiRectangleInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiRectangleInfo](SCADAPI.Model.TScadApiRectangleInfo.md)

### <a id="SCADIPC_Model_IScadIpcRectangle_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcRectangle_GetSide_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSide\(int, ref TExecuteContext\)

```csharp
IScadIpcObject GetSide(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcRectangle_SetGeometry_System_Double_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetGeometry\(double, double, double, double, double, ref TExecuteContext\)

```csharp
void SetGeometry(double X, double Y, double Width, double Height, double Angle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

