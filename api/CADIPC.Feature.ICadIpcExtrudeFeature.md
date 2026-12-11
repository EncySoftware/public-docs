# <a id="CADIPC_Feature_ICadIpcExtrudeFeature"></a> Interface ICadIpcExtrudeFeature

Namespace: [CADIPC.Feature](CADIPC.Feature.md)  
Assembly: CADIPC.Feature.dll  

```csharp
[Guid("6E3A52C1-8D74-4592-BF08-1A9C6B7E3F42")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICadIpcExtrudeFeature
```

## Methods

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_GetBodyId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBodyId\(ref TExecuteContext\)

```csharp
string GetBodyId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_GetDepth_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDepth\(ref TExecuteContext\)

```csharp
double GetDepth(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_GetOperation_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetOperation\(ref TExecuteContext\)

```csharp
TCadIpcBooleanOperation GetOperation(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCadIpcBooleanOperation](CADIPC.Feature.TCadIpcBooleanOperation.md)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_GetThickness_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetThickness\(ref TExecuteContext\)

```csharp
double GetThickness(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_GetThicknessDirection_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetThicknessDirection\(ref TExecuteContext\)

```csharp
bool GetThicknessDirection(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_GetTypeId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTypeId\(ref TExecuteContext\)

```csharp
string GetTypeId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_GetUseThickness_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetUseThickness\(ref TExecuteContext\)

```csharp
bool GetUseThickness(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_SetBodyId_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetBodyId\(string, ref TExecuteContext\)

```csharp
void SetBodyId(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_SetDepth_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetDepth\(double, ref TExecuteContext\)

```csharp
void SetDepth(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_SetOperation_CADIPC_Feature_TCadIpcBooleanOperation_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetOperation\(TCadIpcBooleanOperation, ref TExecuteContext\)

```csharp
void SetOperation(TCadIpcBooleanOperation Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TCadIpcBooleanOperation](CADIPC.Feature.TCadIpcBooleanOperation.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_SetThickness_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetThickness\(double, ref TExecuteContext\)

```csharp
void SetThickness(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_SetThicknessDirection_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetThicknessDirection\(bool, ref TExecuteContext\)

```csharp
void SetThicknessDirection(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Feature_ICadIpcExtrudeFeature_SetUseThickness_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetUseThickness\(bool, ref TExecuteContext\)

```csharp
void SetUseThickness(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

