# <a id="CAMIPC_Application_ICamIpcThemeList"></a> Interface ICamIpcThemeList

Namespace: [CAMIPC.Application](CAMIPC.Application.md)  
Assembly: CAMIPC.Application.dll  

```csharp
[Guid("35C8DCCB-13BA-44DD-A40C-B9F1BF4E59D4")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcThemeList
```

## Methods

### <a id="CAMIPC_Application_ICamIpcThemeList_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Application_ICamIpcThemeList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcThemeList_GetItem_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetItem\(int, ref TExecuteContext\)

```csharp
ICamIpcThemeInfo GetItem(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcThemeInfo](CAMIPC.Application.ICamIpcThemeInfo.md)

