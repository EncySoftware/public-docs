# <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent"></a> Interface ICamIpcToolComponent

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[Guid("70994ED8-5D30-43D5-8199-D6C978C33BF2")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcToolComponent
```

## Properties

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_ID"></a> ID

```csharp
string ID { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_LibraryPath"></a> LibraryPath

```csharp
string LibraryPath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_GetDiameter_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDiameter\(ref TExecuteContext\)

```csharp
double GetDiameter(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_GetKind_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetKind\(ref TExecuteContext\)

```csharp
TCamApiToolComponentKind GetKind(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiToolComponentKind](CAMAPI.ToolAssemblies.TCamApiToolComponentKind.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_GetOverhang_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetOverhang\(ref TExecuteContext\)

```csharp
double GetOverhang(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_GetParameter_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetParameter\(string, ref TExecuteContext\)

```csharp
double GetParameter(string Key, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_GetParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetParameters\(ref TExecuteContext\)

```csharp
IListString GetParameters(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_GetPlugCode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPlugCode\(ref TExecuteContext\)

```csharp
string GetPlugCode(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_GetToolType_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetToolType\(ref TExecuteContext\)

```csharp
string GetToolType(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponent_GetWorkingLength_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetWorkingLength\(ref TExecuteContext\)

```csharp
double GetWorkingLength(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

