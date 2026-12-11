# <a id="CADIPC_Feature_ICadIpcRevolveFeature"></a> Interface ICadIpcRevolveFeature

Namespace: [CADIPC.Feature](CADIPC.Feature.md)  
Assembly: CADIPC.Feature.dll  

```csharp
[Guid("3F6B28D5-4C07-49EA-9B13-7A2E5D80C6F1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICadIpcRevolveFeature
```

## Methods

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_GetAngle_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAngle\(ref TExecuteContext\)

```csharp
double GetAngle(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_GetAxisDirection_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisDirection\(ref TExecuteContext\)

```csharp
TST3DPoint GetAxisDirection(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_GetAxisPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisPoint\(ref TExecuteContext\)

```csharp
TST3DPoint GetAxisPoint(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_GetBodyId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBodyId\(ref TExecuteContext\)

```csharp
string GetBodyId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_GetOperation_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetOperation\(ref TExecuteContext\)

```csharp
TCadIpcBooleanOperation GetOperation(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCadIpcBooleanOperation](CADIPC.Feature.TCadIpcBooleanOperation.md)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_GetTypeId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTypeId\(ref TExecuteContext\)

```csharp
string GetTypeId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_SetAngle_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAngle\(double, ref TExecuteContext\)

```csharp
void SetAngle(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_SetAxisDirection_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAxisDirection\(double, double, double, ref TExecuteContext\)

```csharp
void SetAxisDirection(double X, double Y, double Z, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_SetAxisPoint_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAxisPoint\(double, double, double, ref TExecuteContext\)

```csharp
void SetAxisPoint(double X, double Y, double Z, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_SetBodyId_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetBodyId\(string, ref TExecuteContext\)

```csharp
void SetBodyId(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Feature_ICadIpcRevolveFeature_SetOperation_CADIPC_Feature_TCadIpcBooleanOperation_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetOperation\(TCadIpcBooleanOperation, ref TExecuteContext\)

```csharp
void SetOperation(TCadIpcBooleanOperation Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TCadIpcBooleanOperation](CADIPC.Feature.TCadIpcBooleanOperation.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

