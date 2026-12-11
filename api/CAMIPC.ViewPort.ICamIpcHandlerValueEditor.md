# <a id="CAMIPC_ViewPort_ICamIpcHandlerValueEditor"></a> Interface ICamIpcHandlerValueEditor

Namespace: [CAMIPC.ViewPort](CAMIPC.ViewPort.md)  
Assembly: CAMIPC.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7DD0EC61-6B67-4326-AA75-616192216691")]
public interface ICamIpcHandlerValueEditor
```

## Methods

### <a id="CAMIPC_ViewPort_ICamIpcHandlerValueEditor_OnEditEnded_System_String_"></a> OnEditEnded\(string\)

```csharp
void OnEditEnded(string HandlerIdent)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ViewPort_ICamIpcHandlerValueEditor_OnValueChanged_System_String_System_Double_"></a> OnValueChanged\(string, double\)

```csharp
void OnValueChanged(string HandlerIdent, double Value)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

