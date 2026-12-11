# <a id="CAMAPI_Application_IExtensionMacroBuilder"></a> Interface IExtensionMacroBuilder

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B5D4E3F2-A1C0-4789-8012-3456789ABCDE")]
public interface IExtensionMacroBuilder
```

## Methods

### <a id="CAMAPI_Application_IExtensionMacroBuilder_AddCommand_CAMAPI_Macros_ICamApiMacroCommandData_"></a> AddCommand\(ICamApiMacroCommandData\)

```csharp
void AddCommand(ICamApiMacroCommandData data)
```

#### Parameters

`data` [ICamApiMacroCommandData](CAMAPI.Macros.ICamApiMacroCommandData.md)

### <a id="CAMAPI_Application_IExtensionMacroBuilder_AddCommandAddFixture_System_String_CAMAPI_ModelFormerTypes_TFixtureAddType_"></a> AddCommandAddFixture\(string, TFixtureAddType\)

```csharp
void AddCommandAddFixture(string OperationGuid, TFixtureAddType AddType)
```

#### Parameters

`OperationGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AddType` [TFixtureAddType](CAMAPI.ModelFormerTypes.TFixtureAddType.md)

### <a id="CAMAPI_Application_IExtensionMacroBuilder_AddCommandSetDriveFaceItemProperties_System_String_System_String_System_Boolean_System_Boolean_System_Double_System_Int32_System_Int32_System_Double_CAMAPI_Generic_List_IListString_System_Int64_"></a> AddCommandSetDriveFaceItemProperties\(string, string, bool, bool, double, int, int, double, IListString, long\)

```csharp
void AddCommandSetDriveFaceItemProperties(string OperationGuid, string ItemCaption, bool AlternateFrontSide, bool AlternateStreamlines, double StepAmount, int StepMethod, int CurvesDistribution, double Stock, IListString Faces, long ItemPointer)
```

#### Parameters

`OperationGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemCaption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AlternateFrontSide` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`AlternateStreamlines` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`StepAmount` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepMethod` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`CurvesDistribution` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Faces` [IListString](CAMAPI.Generic.List.IListString.md)

`ItemPointer` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_Application_IExtensionMacroBuilder_Build_System_String_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Build\(string, string, string, string, out TResultStatus\)

```csharp
string Build(string Id, string Caption, string Description, string MacroPath, out TResultStatus ret)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Description` [string](https://learn.microsoft.com/dotnet/api/system.string)

`MacroPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Application_IExtensionMacroBuilder_CheckEnvironment_CAMAPI_Macros_ICamApiMacroBuilderLanguageSettings_CAMAPI_ResultStatus_TResultStatus__"></a> CheckEnvironment\(ICamApiMacroBuilderLanguageSettings, out TResultStatus\)

```csharp
void CheckEnvironment(ICamApiMacroBuilderLanguageSettings languageSettings, out TResultStatus ret)
```

#### Parameters

`languageSettings` [ICamApiMacroBuilderLanguageSettings](CAMAPI.Macros.ICamApiMacroBuilderLanguageSettings.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_IExtensionMacroBuilder_CreateMacro_CAMAPI_Application_IExtensionMacroBuilderContext_CAMAPI_Macros_ICamApiMacroBuilderSettings_CAMAPI_Macros_ICamApiMacroBuilderLanguageSettings_CAMAPI_ResultStatus_TResultStatus__"></a> CreateMacro\(IExtensionMacroBuilderContext, ICamApiMacroBuilderSettings, ICamApiMacroBuilderLanguageSettings, out TResultStatus\)

```csharp
string CreateMacro(IExtensionMacroBuilderContext Context, ICamApiMacroBuilderSettings mainSettings, ICamApiMacroBuilderLanguageSettings languageSettings, out TResultStatus ret)
```

#### Parameters

`Context` [IExtensionMacroBuilderContext](CAMAPI.Application.IExtensionMacroBuilderContext.md)

`mainSettings` [ICamApiMacroBuilderSettings](CAMAPI.Macros.ICamApiMacroBuilderSettings.md)

`languageSettings` [ICamApiMacroBuilderLanguageSettings](CAMAPI.Macros.ICamApiMacroBuilderLanguageSettings.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Application_IExtensionMacroBuilder_OpenInEditor_System_String_CAMAPI_Application_IExtensionMacroBuilderContext_CAMAPI_ResultStatus_TResultStatus__"></a> OpenInEditor\(string, IExtensionMacroBuilderContext, out TResultStatus\)

```csharp
void OpenInEditor(string MacroPath, IExtensionMacroBuilderContext Context, out TResultStatus ret)
```

#### Parameters

`MacroPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Context` [IExtensionMacroBuilderContext](CAMAPI.Application.IExtensionMacroBuilderContext.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_IExtensionMacroBuilder_Reset"></a> Reset\(\)

```csharp
void Reset()
```

### <a id="CAMAPI_Application_IExtensionMacroBuilder_SetupEnvironment_CAMAPI_Macros_ICamApiMacroBuilderLanguageSettings_CAMAPI_ResultStatus_TResultStatus__"></a> SetupEnvironment\(ICamApiMacroBuilderLanguageSettings, out TResultStatus\)

```csharp
void SetupEnvironment(ICamApiMacroBuilderLanguageSettings languageSettings, out TResultStatus ret)
```

#### Parameters

`languageSettings` [ICamApiMacroBuilderLanguageSettings](CAMAPI.Macros.ICamApiMacroBuilderLanguageSettings.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

