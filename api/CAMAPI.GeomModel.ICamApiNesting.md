# <a id="CAMAPI_GeomModel_ICamApiNesting"></a> Interface ICamApiNesting

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7959BE1F-775A-4352-8FEA-2B3FF9ACA632")]
public interface ICamApiNesting
```

## Properties

### <a id="CAMAPI_GeomModel_ICamApiNesting_AllPartsFit"></a> AllPartsFit

```csharp
bool AllPartsFit { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICamApiNesting_CombineParts"></a> CombineParts

```csharp
bool CombineParts { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICamApiNesting_CopiesMultiplier"></a> CopiesMultiplier

```csharp
int CopiesMultiplier { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICamApiNesting_IgnoredContourCount"></a> IgnoredContourCount

```csharp
int IgnoredContourCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICamApiNesting_IsRunning"></a> IsRunning

```csharp
bool IsRunning { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICamApiNesting_MakeSheetProfile"></a> MakeSheetProfile

```csharp
bool MakeSheetProfile { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICamApiNesting_Material"></a> Material

```csharp
string Material { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeomModel_ICamApiNesting_MirrorParts"></a> MirrorParts

```csharp
bool MirrorParts { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICamApiNesting_PartCount"></a> PartCount

```csharp
int PartCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICamApiNesting_PartsInHoles"></a> PartsInHoles

```csharp
bool PartsInHoles { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICamApiNesting_PlacementCount"></a> PlacementCount

```csharp
int PlacementCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICamApiNesting_Quality"></a> Quality

```csharp
TCamApiNestingQuality Quality { get; set; }
```

#### Property Value

 [TCamApiNestingQuality](CAMAPI.GeomModel.TCamApiNestingQuality.md)

### <a id="CAMAPI_GeomModel_ICamApiNesting_Rotation"></a> Rotation

```csharp
TCamApiNestingRotation Rotation { get; set; }
```

#### Property Value

 [TCamApiNestingRotation](CAMAPI.GeomModel.TCamApiNestingRotation.md)

### <a id="CAMAPI_GeomModel_ICamApiNesting_RunProgress"></a> RunProgress

```csharp
double RunProgress { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_GeomModel_ICamApiNesting_SheetCount"></a> SheetCount

```csharp
int SheetCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICamApiNesting_Thickness"></a> Thickness

```csharp
double Thickness { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_GeomModel_ICamApiNesting_UnnestedCopyCount"></a> UnnestedCopyCount

```csharp
int UnnestedCopyCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_GeomModel_ICamApiNesting_AddSheet_CAMAPI_ResultStatus_TResultStatus__"></a> AddSheet\(out TResultStatus\)

```csharp
ICamApiNestingSheet AddSheet(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNestingSheet](CAMAPI.GeomModel.ICamApiNestingSheet.md)

### <a id="CAMAPI_GeomModel_ICamApiNesting_CancelRun_CAMAPI_ResultStatus_TResultStatus__"></a> CancelRun\(out TResultStatus\)

```csharp
void CancelRun(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICamApiNesting_GetIgnoredContour_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetIgnoredContour\(int, out TResultStatus\)

```csharp
ICamApiNestingIgnoredContour GetIgnoredContour(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNestingIgnoredContour](CAMAPI.GeomModel.ICamApiNestingIgnoredContour.md)

### <a id="CAMAPI_GeomModel_ICamApiNesting_GetPart_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetPart\(int, out TResultStatus\)

```csharp
ICamApiNestingPart GetPart(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNestingPart](CAMAPI.GeomModel.ICamApiNestingPart.md)

### <a id="CAMAPI_GeomModel_ICamApiNesting_GetPlacement_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetPlacement\(int, out TResultStatus\)

```csharp
ICamApiNestingPlacement GetPlacement(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNestingPlacement](CAMAPI.GeomModel.ICamApiNestingPlacement.md)

### <a id="CAMAPI_GeomModel_ICamApiNesting_GetSheet_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetSheet\(int, out TResultStatus\)

```csharp
ICamApiNestingSheet GetSheet(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNestingSheet](CAMAPI.GeomModel.ICamApiNestingSheet.md)

### <a id="CAMAPI_GeomModel_ICamApiNesting_RemoveSheet_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> RemoveSheet\(int, out TResultStatus\)

```csharp
void RemoveSheet(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICamApiNesting_Run_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> Run\(bool, out TResultStatus\)

```csharp
void Run(bool AutoAddSheets, out TResultStatus ret)
```

#### Parameters

`AutoAddSheets` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICamApiNesting_RunSheet_System_Int32_System_Boolean_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> RunSheet\(int, bool, bool, out TResultStatus\)

```csharp
void RunSheet(int SheetIndex, bool KeepPlaced, bool AutoAddSheets, out TResultStatus ret)
```

#### Parameters

`SheetIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`KeepPlaced` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`AutoAddSheets` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

