# <a id="CADIPC_Feature_ICadIpcChamferFeature"></a> Interface ICadIpcChamferFeature

Namespace: [CADIPC.Feature](CADIPC.Feature.md)  
Assembly: CADIPC.Feature.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("4C82F6D1-7E5A-4B3C-9A1F-6D0B3E8A2C74")]
public interface ICadIpcChamferFeature
```

## Methods

### <a id="CADIPC_Feature_ICadIpcChamferFeature_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcChamferFeature_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcChamferFeature_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcChamferFeature_GetSize_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSize\(ref TExecuteContext\)

```csharp
double GetSize(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_Feature_ICadIpcChamferFeature_GetTypeId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTypeId\(ref TExecuteContext\)

```csharp
string GetTypeId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcChamferFeature_SetSize_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetSize\(double, ref TExecuteContext\)

```csharp
void SetSize(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

