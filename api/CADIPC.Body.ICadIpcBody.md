# <a id="CADIPC_Body_ICadIpcBody"></a> Interface ICadIpcBody

Namespace: [CADIPC.Body](CADIPC.Body.md)  
Assembly: CADIPC.Body.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9B21A5D8-3E14-4F7B-A682-5C8E2D4A9C10")]
public interface ICadIpcBody
```

## Methods

### <a id="CADIPC_Body_ICadIpcBody_GetBoxMax_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBoxMax\(ref TExecuteContext\)

```csharp
TST3DPoint GetBoxMax(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CADIPC_Body_ICadIpcBody_GetBoxMin_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBoxMin\(ref TExecuteContext\)

```csharp
TST3DPoint GetBoxMin(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CADIPC_Body_ICadIpcBody_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Body_ICadIpcBody_GetEdgeCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEdgeCount\(ref TExecuteContext\)

```csharp
int GetEdgeCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_Body_ICadIpcBody_GetEdgeId_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEdgeId\(int, ref TExecuteContext\)

```csharp
string GetEdgeId(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Body_ICadIpcBody_GetFaceCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFaceCount\(ref TExecuteContext\)

```csharp
int GetFaceCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_Body_ICadIpcBody_GetFaceId_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFaceId\(int, ref TExecuteContext\)

```csharp
string GetFaceId(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Body_ICadIpcBody_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Body_ICadIpcBody_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Body_ICadIpcBody_GetIsSolid_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsSolid\(ref TExecuteContext\)

```csharp
bool GetIsSolid(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

