# <a id="STXMLPropTypes_IST_PropEventsHandler"></a> Interface IST\_PropEventsHandler

Namespace: [STXMLPropTypes](STXMLPropTypes.md)  
Assembly: STXMLPropTypes.dll  

```csharp
[Guid("35CDD629-42B6-4025-ADCB-91D8E6568AEB")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_PropEventsHandler : IST_AbstractPropEventsHandler
```

#### Implements

[IST\_AbstractPropEventsHandler](STXMLPropTypes.IST\_AbstractPropEventsHandler.md)

## Methods

### <a id="STXMLPropTypes_IST_PropEventsHandler_OnST_XMLPropertyChange_STXMLPropTypes_IST_XMLPropPointer_STXMLPropTypes_IST_XMLPropPointer_"></a> OnST\_XMLPropertyChange\(IST\_XMLPropPointer, IST\_XMLPropPointer\)

```csharp
void OnST_XMLPropertyChange(IST_XMLPropPointer Sender, IST_XMLPropPointer ChangedProp)
```

#### Parameters

`Sender` [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

`ChangedProp` [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

