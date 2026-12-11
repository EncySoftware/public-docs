# <a id="CAMAPI_Application_ICamApiSmartHintBuilder"></a> Interface ICamApiSmartHintBuilder

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[Guid("4C8A8D98-5722-40B5-88A8-32FD98C0F796")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiSmartHintBuilder
```

## Methods

### <a id="CAMAPI_Application_ICamApiSmartHintBuilder_AddHint_STXMLPropTypes_IST_XMLPropPointer_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddHint\(IST\_XMLPropPointer, string, string, string, out TResultStatus\)

```csharp
void AddHint(IST_XMLPropPointer Prop, string PropValue, string Image, string Text, out TResultStatus ResultStatus)
```

#### Parameters

`Prop` [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

`PropValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Image` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Text` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiSmartHintBuilder_AddTranslation_System_Int32_STXMLPropTypes_IST_XMLPropPointer_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddTranslation\(int, IST\_XMLPropPointer, string, string, out TResultStatus\)

```csharp
void AddTranslation(int LanguageId, IST_XMLPropPointer Prop, string PropValue, string Text, out TResultStatus ResultStatus)
```

#### Parameters

`LanguageId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Prop` [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

`PropValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Text` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

