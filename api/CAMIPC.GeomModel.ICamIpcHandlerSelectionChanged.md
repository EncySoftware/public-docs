# <a id="CAMIPC_GeomModel_ICamIpcHandlerSelectionChanged"></a> Interface ICamIpcHandlerSelectionChanged

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[Guid("1C182A66-EA26-4326-9CD5-4A6DA530B252")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcHandlerSelectionChanged
```

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcHandlerSelectionChanged_SelectionChanged_System_String_CAMAPI_Generic_List_IListString_CAMAPI_Generic_List_IListString_"></a> SelectionChanged\(string, IListString, IListString\)

```csharp
void SelectionChanged(string HandlerIdent, IListString AddedNodes, IListString RemovedNodes)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AddedNodes` [IListString](CAMAPI.Generic.List.IListString.md)

`RemovedNodes` [IListString](CAMAPI.Generic.List.IListString.md)

