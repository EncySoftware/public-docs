# <a id="CAMIPC_Utilities_ICamIpcUtilityManager"></a> Interface ICamIpcUtilityManager

Namespace: [CAMIPC.Utilities](CAMIPC.Utilities.md)  
Assembly: CAMIPC.Utilities.dll  

```csharp
[Guid("2768875B-6783-45F0-8FA8-3F8711D1AC27")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcUtilityManager
```

## Methods

### <a id="CAMIPC_Utilities_ICamIpcUtilityManager_Execute_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Execute\(string, ref TExecuteContext\)

```csharp
void Execute(string Uid, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Uid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Utilities_ICamIpcUtilityManager_GetListInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetListInfo\(ref TExecuteContext\)

```csharp
ICamIpcListUtilityInfo GetListInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcListUtilityInfo](CAMIPC.Utilities.ICamIpcListUtilityInfo.md)

### <a id="CAMIPC_Utilities_ICamIpcUtilityManager_GetUtilsUiInfoJson_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetUtilsUiInfoJson\(ref TExecuteContext\)

```csharp
string GetUtilsUiInfoJson(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Utilities_ICamIpcUtilityManager_Reload"></a> Reload\(\)

```csharp
void Reload()
```

