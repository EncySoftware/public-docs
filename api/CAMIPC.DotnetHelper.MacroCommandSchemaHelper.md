# <a id="CAMIPC_DotnetHelper_MacroCommandSchemaHelper"></a> Class MacroCommandSchemaHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMacroCommandSchema](CAMIPC.Macros.ICamIpcMacroCommandSchema.md).
Describes the field keys each command type expects (for CreateCommandData/Set*).

```csharp
public static class MacroCommandSchemaHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroCommandSchemaHelper](CAMIPC.DotnetHelper.MacroCommandSchemaHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroCommandSchemaHelper_GetClassItemCommand_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandSchema__CAMAPI_Macros_TMacroCommandType_System_String_"></a> GetClassItemCommand\(ComWrapper<ICamIpcMacroCommandSchema\>, TMacroCommandType, string\)

Field list for one variant of a model-item command, selected by discriminator
(e.g. SetWorkpiecePrimitive — discriminator is the item class name). Empty list if unknown.

```csharp
public static ComWrapper<ICamIpcMacroCommandFieldList> GetClassItemCommand(this ComWrapper<ICamIpcMacroCommandSchema> com, TMacroCommandType commandType, string discriminator)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandSchema](CAMIPC.Macros.ICamIpcMacroCommandSchema.md)\>

`commandType` [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

`discriminator` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md)\>

### <a id="CAMIPC_DotnetHelper_MacroCommandSchemaHelper_GetFlatCommand_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandSchema__CAMAPI_Macros_TMacroCommandType_"></a> GetFlatCommand\(ComWrapper<ICamIpcMacroCommandSchema\>, TMacroCommandType\)

Field list for a flat command (fixed key set). For variant (model-item) commands this
returns the common keys including the discriminator; use [GetClassItemCommand(ComWrapper\<ICamIpcMacroCommandSchema\>, TMacroCommandType, string)](CAMIPC.DotnetHelper.MacroCommandSchemaHelper.md#CAMIPC_DotnetHelper_MacroCommandSchemaHelper_GetClassItemCommand_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandSchema__CAMAPI_Macros_TMacroCommandType_System_String_)
for the variant-specific keys. Empty list if not documented yet.

```csharp
public static ComWrapper<ICamIpcMacroCommandFieldList> GetFlatCommand(this ComWrapper<ICamIpcMacroCommandSchema> com, TMacroCommandType commandType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandSchema](CAMIPC.Macros.ICamIpcMacroCommandSchema.md)\>

`commandType` [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md)\>

