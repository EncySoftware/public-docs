# <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams"></a> Interface ICamApiBridgeParams

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("D625AA38-009E-4108-B433-CFD40507B0FD")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiBridgeParams
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_GetReplaceExistingBridges"></a> GetReplaceExistingBridges\(\)

```csharp
bool GetReplaceExistingBridges()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_GetScope"></a> GetScope\(\)

```csharp
TBridgeScope GetScope()
```

#### Returns

 [TBridgeScope](CAMAPI.ModelFormerTypes.TBridgeScope.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_GetSelectedOnly"></a> GetSelectedOnly\(\)

```csharp
bool GetSelectedOnly()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_GetStrategyIsAreaDensity_CAMAPI_ModelFormerTypes_TBridgeDimMode__System_Double__System_Int32__System_Boolean__CAMAPI_ModelFormerTypes_TBridgeDimMode__System_Double__"></a> GetStrategyIsAreaDensity\(out TBridgeDimMode, out double, out int, out bool, out TBridgeDimMode, out double\)

```csharp
bool GetStrategyIsAreaDensity(out TBridgeDimMode AreaDensityMode, out double AreaDensityValue, out int MinimalBridgeCount, out bool AvoidCorners, out TBridgeDimMode MergeTabsValueMode, out double MergeTabsValue)
```

#### Parameters

`AreaDensityMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`AreaDensityValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MinimalBridgeCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AvoidCorners` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`MergeTabsValueMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`MergeTabsValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_GetStrategyIsLinearDensity_CAMAPI_ModelFormerTypes_TBridgeDimMode__System_Double__System_Int32__System_Boolean__CAMAPI_ModelFormerTypes_TBridgeDimMode__System_Double__"></a> GetStrategyIsLinearDensity\(out TBridgeDimMode, out double, out int, out bool, out TBridgeDimMode, out double\)

```csharp
bool GetStrategyIsLinearDensity(out TBridgeDimMode LinearDensityMode, out double LinearDensityValue, out int MinimalBridgeCount, out bool AvoidCorners, out TBridgeDimMode MergeTabsValueMode, out double MergeTabsValue)
```

#### Parameters

`LinearDensityMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`LinearDensityValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MinimalBridgeCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AvoidCorners` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`MergeTabsValueMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`MergeTabsValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_GetStrategyIsQuantityPerCount_System_Int32__System_Boolean__CAMAPI_ModelFormerTypes_TBridgeDimMode__System_Double__"></a> GetStrategyIsQuantityPerCount\(out int, out bool, out TBridgeDimMode, out double\)

```csharp
bool GetStrategyIsQuantityPerCount(out int DesiredBridgeCount, out bool AvoidCorners, out TBridgeDimMode MergeTabsValueMode, out double MergeTabsValue)
```

#### Parameters

`DesiredBridgeCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AvoidCorners` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`MergeTabsValueMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`MergeTabsValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_GetTabHeight_CAMAPI_ModelFormerTypes_TBridgeHeightMode__System_Double__"></a> GetTabHeight\(out TBridgeHeightMode, out double\)

```csharp
void GetTabHeight(out TBridgeHeightMode Mode, out double Value)
```

#### Parameters

`Mode` [TBridgeHeightMode](CAMAPI.ModelFormerTypes.TBridgeHeightMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_GetTabHeightIsDefault"></a> GetTabHeightIsDefault\(\)

```csharp
bool GetTabHeightIsDefault()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_GetTabSize_CAMAPI_ModelFormerTypes_TBridgeDimMode__System_Double__"></a> GetTabSize\(out TBridgeDimMode, out double\)

```csharp
void GetTabSize(out TBridgeDimMode Mode, out double Value)
```

#### Parameters

`Mode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_GetTabSizeIsDefault"></a> GetTabSizeIsDefault\(\)

```csharp
bool GetTabSizeIsDefault()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_SetReplaceExistingBridges_System_Boolean_"></a> SetReplaceExistingBridges\(bool\)

```csharp
void SetReplaceExistingBridges(bool Value)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_SetScope_CAMAPI_ModelFormerTypes_TBridgeScope_"></a> SetScope\(TBridgeScope\)

```csharp
void SetScope(TBridgeScope Scope)
```

#### Parameters

`Scope` [TBridgeScope](CAMAPI.ModelFormerTypes.TBridgeScope.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_SetSelectedOnly_System_Boolean_"></a> SetSelectedOnly\(bool\)

```csharp
void SetSelectedOnly(bool Value)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_SetStrategyIsAreaDensity_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_System_Int32_System_Boolean_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetStrategyIsAreaDensity\(TBridgeDimMode, double, int, bool, TBridgeDimMode, double\)

```csharp
void SetStrategyIsAreaDensity(TBridgeDimMode AreaDensityMode, double AreaDensityValue, int MinimalBridgeCount, bool AvoidCorners, TBridgeDimMode MergeTabsValueMode, double MergeTabsValue)
```

#### Parameters

`AreaDensityMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`AreaDensityValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MinimalBridgeCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AvoidCorners` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`MergeTabsValueMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`MergeTabsValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_SetStrategyIsLinearDensity_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_System_Int32_System_Boolean_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetStrategyIsLinearDensity\(TBridgeDimMode, double, int, bool, TBridgeDimMode, double\)

```csharp
void SetStrategyIsLinearDensity(TBridgeDimMode LinearDensityMode, double LinearDensityValue, int MinimalBridgeCount, bool AvoidCorners, TBridgeDimMode MergeTabsValueMode, double MergeTabsValue)
```

#### Parameters

`LinearDensityMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`LinearDensityValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MinimalBridgeCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AvoidCorners` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`MergeTabsValueMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`MergeTabsValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_SetStrategyIsQuantityPerCount_System_Int32_System_Boolean_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetStrategyIsQuantityPerCount\(int, bool, TBridgeDimMode, double\)

```csharp
void SetStrategyIsQuantityPerCount(int DesiredBridgeCount, bool AvoidCorners, TBridgeDimMode MergeTabsValueMode, double MergeTabsValue)
```

#### Parameters

`DesiredBridgeCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AvoidCorners` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`MergeTabsValueMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`MergeTabsValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_SetTabHeight_CAMAPI_ModelFormerTypes_TBridgeHeightMode_System_Double_"></a> SetTabHeight\(TBridgeHeightMode, double\)

```csharp
void SetTabHeight(TBridgeHeightMode Mode, double Value)
```

#### Parameters

`Mode` [TBridgeHeightMode](CAMAPI.ModelFormerTypes.TBridgeHeightMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_SetTabHeightIsDefault_System_Boolean_"></a> SetTabHeightIsDefault\(bool\)

```csharp
void SetTabHeightIsDefault(bool IsDefault)
```

#### Parameters

`IsDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_SetTabSize_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetTabSize\(TBridgeDimMode, double\)

```csharp
void SetTabSize(TBridgeDimMode Mode, double Value)
```

#### Parameters

`Mode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBridgeParams_SetTabSizeIsDefault_System_Boolean_"></a> SetTabSizeIsDefault\(bool\)

```csharp
void SetTabSizeIsDefault(bool IsDefault)
```

#### Parameters

`IsDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

