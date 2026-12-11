# <a id="CADIPC_Feature_ICadIpcFeature"></a> Interface ICadIpcFeature

Namespace: [CADIPC.Feature](CADIPC.Feature.md)  
Assembly: CADIPC.Feature.dll  

```csharp
[Guid("7D2F81A4-9B65-43E0-8A17-3C4F6E5D2B91")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICadIpcFeature
```

## Methods

### <a id="CADIPC_Feature_ICadIpcFeature_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcFeature_GetFace_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFace\(int, ref TExecuteContext\)

```csharp
ICadIpcFace GetFace(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcFace](CADIPC.Body.ICadIpcFace.md)

### <a id="CADIPC_Feature_ICadIpcFeature_GetFaceCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFaceCount\(ref TExecuteContext\)

```csharp
int GetFaceCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_Feature_ICadIpcFeature_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcFeature_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcFeature_GetIsValid_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsValid\(ref TExecuteContext\)

```csharp
bool GetIsValid(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADIPC_Feature_ICadIpcFeature_GetTypeId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTypeId\(ref TExecuteContext\)

```csharp
string GetTypeId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcFeature_SetCaption_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCaption\(string, ref TExecuteContext\)

```csharp
void SetCaption(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

