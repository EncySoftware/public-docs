# <a id="CAMIPC_ApplicationMainForm_ICamIpcInterfaceTextList"></a> Interface ICamIpcInterfaceTextList

Namespace: [CAMIPC.ApplicationMainForm](CAMIPC.ApplicationMainForm.md)  
Assembly: CAMIPC.ApplicationMainForm.dll  

```csharp
[Guid("731591AF-396D-4157-B4C5-C1C06C9CFF85")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcInterfaceTextList
```

## Methods

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInterfaceTextList_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInterfaceTextList_GetItem_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetItem\(int, ref TExecuteContext\)

```csharp
ICamIpcInterfaceText GetItem(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcInterfaceText](CAMIPC.ApplicationMainForm.ICamIpcInterfaceText.md)

