# <a id="CADIPC_Feature_ICadIpcFilletFeature"></a> Interface ICadIpcFilletFeature

Namespace: [CADIPC.Feature](CADIPC.Feature.md)  
Assembly: CADIPC.Feature.dll  

```csharp
[Guid("7A91C5E2-3B6D-4F0A-9C2E-8F4D1B7A5E63")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICadIpcFilletFeature
```

## Methods

### <a id="CADIPC_Feature_ICadIpcFilletFeature_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcFilletFeature_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcFilletFeature_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcFilletFeature_GetRadius_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRadius\(ref TExecuteContext\)

```csharp
double GetRadius(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_Feature_ICadIpcFilletFeature_GetTypeId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTypeId\(ref TExecuteContext\)

```csharp
string GetTypeId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcFilletFeature_SetRadius_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRadius\(double, ref TExecuteContext\)

```csharp
void SetRadius(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

