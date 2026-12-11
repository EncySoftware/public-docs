# <a id="CAMAPI_Utilities_ICamApiUtilityManager"></a> Interface ICamApiUtilityManager

Namespace: [CAMAPI.Utilities](CAMAPI.Utilities.md)  
Assembly: CAMAPI.Utilities.dll  

```csharp
[Guid("7E8DF7A7-D9D0-467E-8A51-CEF4711ED362")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiUtilityManager
```

## Properties

### <a id="CAMAPI_Utilities_ICamApiUtilityManager_EmbeddedSystemUtils"></a> EmbeddedSystemUtils

```csharp
ICamApiUtilitiesList EmbeddedSystemUtils { get; }
```

#### Property Value

 [ICamApiUtilitiesList](CAMAPI.Utilities.ICamApiUtilitiesList.md)

### <a id="CAMAPI_Utilities_ICamApiUtilityManager_ExtensionUtils"></a> ExtensionUtils

```csharp
ICamApiUtilitiesList ExtensionUtils { get; }
```

#### Property Value

 [ICamApiUtilitiesList](CAMAPI.Utilities.ICamApiUtilitiesList.md)

### <a id="CAMAPI_Utilities_ICamApiUtilityManager_SummaryUtilsList"></a> SummaryUtilsList

```csharp
ICamApiUtilitiesList SummaryUtilsList { get; }
```

#### Property Value

 [ICamApiUtilitiesList](CAMAPI.Utilities.ICamApiUtilitiesList.md)

### <a id="CAMAPI_Utilities_ICamApiUtilityManager_UserUtils"></a> UserUtils

```csharp
ICamApiListUtilityInfo UserUtils { get; }
```

#### Property Value

 [ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)

## Methods

### <a id="CAMAPI_Utilities_ICamApiUtilityManager_Execute_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Execute\(string, out TResultStatus\)

```csharp
void Execute(string Uid, out TResultStatus ResultStatus)
```

#### Parameters

`Uid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Utilities_ICamApiUtilityManager_GetListInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetListInfo\(out TResultStatus\)

```csharp
ICamApiListUtilityInfo GetListInfo(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)

### <a id="CAMAPI_Utilities_ICamApiUtilityManager_GetUtilsUiInfoJson"></a> GetUtilsUiInfoJson\(\)

```csharp
string GetUtilsUiInfoJson()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Utilities_ICamApiUtilityManager_Reload"></a> Reload\(\)

```csharp
void Reload()
```

