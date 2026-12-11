# <a id="CAMAPI_Macros_ICamApiMacroCommandSchema"></a> Interface ICamApiMacroCommandSchema

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("EE26CA0B-8EEE-445C-AF9E-36E26C4F4485")]
public interface ICamApiMacroCommandSchema
```

## Methods

### <a id="CAMAPI_Macros_ICamApiMacroCommandSchema_GetClassItemCommand_CAMAPI_Macros_TMacroCommandType_System_String_"></a> GetClassItemCommand\(TMacroCommandType, string\)

```csharp
ICamApiMacroCommandFieldList GetClassItemCommand(TMacroCommandType CommandType, string Discriminator)
```

#### Parameters

`CommandType` [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

`Discriminator` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiMacroCommandFieldList](CAMAPI.Macros.ICamApiMacroCommandFieldList.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandSchema_GetFlatCommand_CAMAPI_Macros_TMacroCommandType_"></a> GetFlatCommand\(TMacroCommandType\)

```csharp
ICamApiMacroCommandFieldList GetFlatCommand(TMacroCommandType CommandType)
```

#### Parameters

`CommandType` [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

#### Returns

 [ICamApiMacroCommandFieldList](CAMAPI.Macros.ICamApiMacroCommandFieldList.md)

