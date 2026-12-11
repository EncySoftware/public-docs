# <a id="SCADIPC_Model_IScadIpcProfile"></a> Interface IScadIpcProfile

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("7EC63CEF-99B7-5A8D-AB0E-1CFFF2E81D1A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcProfile
```

## Methods

### <a id="SCADIPC_Model_IScadIpcProfile_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiProfileInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiProfileInfo](SCADAPI.Model.TScadApiProfileInfo.md)

### <a id="SCADIPC_Model_IScadIpcProfile_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcProfile_GetSegment_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSegment\(int, ref TExecuteContext\)

```csharp
IScadIpcObject GetSegment(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcProfile_SetGeometry_SCADIPC_Model_IScadIpcProfileGeometry_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetGeometry\(IScadIpcProfileGeometry, ref TExecuteContext\)

```csharp
void SetGeometry(IScadIpcProfileGeometry Geometry, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Geometry` [IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

