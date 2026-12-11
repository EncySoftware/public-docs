# <a id="CAMAPI_Application_ICamApiSmartHintManager"></a> Interface ICamApiSmartHintManager

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[Guid("4F0485F0-35D9-423E-8D0A-4A00DE3E00D8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiSmartHintManager
```

## Methods

### <a id="CAMAPI_Application_ICamApiSmartHintManager_CreateHintBuilder_System_String_System_String_System_String_System_Int32_CAMAPI_Application_TCamApiSmartHintBuildMode_CAMAPI_ResultStatus_TResultStatus__"></a> CreateHintBuilder\(string, string, string, int, TCamApiSmartHintBuildMode, out TResultStatus\)

```csharp
ICamApiSmartHintBuilder CreateHintBuilder(string HintsFile, string ImagesFolder, string TranslationsFolder, int LanguageId, TCamApiSmartHintBuildMode Mode, out TResultStatus ResultStatus)
```

#### Parameters

`HintsFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ImagesFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TranslationsFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`LanguageId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Mode` [TCamApiSmartHintBuildMode](CAMAPI.Application.TCamApiSmartHintBuildMode.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiSmartHintBuilder](CAMAPI.Application.ICamApiSmartHintBuilder.md)

### <a id="CAMAPI_Application_ICamApiSmartHintManager_LoadSmartHints_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> LoadSmartHints\(string, string, string, out TResultStatus\)

```csharp
void LoadSmartHints(string HintsFile, string ImagesFolder, string TranslationsFolder, out TResultStatus ResultStatus)
```

#### Parameters

`HintsFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ImagesFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TranslationsFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

