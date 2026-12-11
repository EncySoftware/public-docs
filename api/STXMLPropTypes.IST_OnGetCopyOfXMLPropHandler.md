# <a id="STXMLPropTypes_IST_OnGetCopyOfXMLPropHandler"></a> Interface IST\_OnGetCopyOfXMLPropHandler

Namespace: [STXMLPropTypes](STXMLPropTypes.md)  
Assembly: STXMLPropTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("43872D22-05B5-4BB0-9207-E21EB3C9185D")]
public interface IST_OnGetCopyOfXMLPropHandler : IST_AbstractPropEventsHandler
```

#### Implements

[IST\_AbstractPropEventsHandler](STXMLPropTypes.IST\_AbstractPropEventsHandler.md)

## Methods

### <a id="STXMLPropTypes_IST_OnGetCopyOfXMLPropHandler_OnST_XMLPropertyGetCopyOfHandler_STXMLPropTypes_IST_XMLPropPointer_STXMLPropTypes_IST_AbstractPropEventsHandler_System_String_STXMLPropTypes_IST_AbstractPropEventsHandler__System_String__"></a> OnST\_XMLPropertyGetCopyOfHandler\(IST\_XMLPropPointer, IST\_AbstractPropEventsHandler, string, out IST\_AbstractPropEventsHandler, out string\)

```csharp
void OnST_XMLPropertyGetCopyOfHandler(IST_XMLPropPointer SrcProp, IST_AbstractPropEventsHandler SrcHandler, string SrcHandlerName, out IST_AbstractPropEventsHandler NewHandler, out string NewHandlerName)
```

#### Parameters

`SrcProp` [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

`SrcHandler` [IST\_AbstractPropEventsHandler](STXMLPropTypes.IST\_AbstractPropEventsHandler.md)

`SrcHandlerName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`NewHandler` [IST\_AbstractPropEventsHandler](STXMLPropTypes.IST\_AbstractPropEventsHandler.md)

`NewHandlerName` [string](https://learn.microsoft.com/dotnet/api/system.string)

