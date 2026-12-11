# <a id="CAMIPC_GeomModel_ICamIpcNesting"></a> Interface ICamIpcNesting

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5858B59B-6EBF-46B2-9F99-50FE793DC534")]
public interface ICamIpcNesting
```

## Properties

### <a id="CAMIPC_GeomModel_ICamIpcNesting_AllPartsFit"></a> AllPartsFit

```csharp
bool AllPartsFit { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_CombineParts"></a> CombineParts

```csharp
bool CombineParts { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_CopiesMultiplier"></a> CopiesMultiplier

```csharp
int CopiesMultiplier { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_IgnoredContourCount"></a> IgnoredContourCount

```csharp
int IgnoredContourCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_IsRunning"></a> IsRunning

```csharp
bool IsRunning { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_MakeSheetProfile"></a> MakeSheetProfile

```csharp
bool MakeSheetProfile { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_Material"></a> Material

```csharp
string Material { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_MirrorParts"></a> MirrorParts

```csharp
bool MirrorParts { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_PartCount"></a> PartCount

```csharp
int PartCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_PartsInHoles"></a> PartsInHoles

```csharp
bool PartsInHoles { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_PlacementCount"></a> PlacementCount

```csharp
int PlacementCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_Quality"></a> Quality

```csharp
TCamApiNestingQuality Quality { get; set; }
```

#### Property Value

 [TCamApiNestingQuality](CAMAPI.GeomModel.TCamApiNestingQuality.md)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_Rotation"></a> Rotation

```csharp
TCamApiNestingRotation Rotation { get; set; }
```

#### Property Value

 [TCamApiNestingRotation](CAMAPI.GeomModel.TCamApiNestingRotation.md)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_RunProgress"></a> RunProgress

```csharp
double RunProgress { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_SheetCount"></a> SheetCount

```csharp
int SheetCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_Thickness"></a> Thickness

```csharp
double Thickness { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_UnnestedCopyCount"></a> UnnestedCopyCount

```csharp
int UnnestedCopyCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcNesting_AddSheet_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddSheet\(ref TExecuteContext\)

```csharp
ICamIpcNestingSheet AddSheet(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNestingSheet](CAMIPC.GeomModel.ICamIpcNestingSheet.md)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_CancelRun_CAMIPC_ExecuteContext_TExecuteContext__"></a> CancelRun\(ref TExecuteContext\)

```csharp
void CancelRun(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_GetIgnoredContour_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIgnoredContour\(int, ref TExecuteContext\)

```csharp
ICamIpcNestingIgnoredContour GetIgnoredContour(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNestingIgnoredContour](CAMIPC.GeomModel.ICamIpcNestingIgnoredContour.md)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_GetPart_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPart\(int, ref TExecuteContext\)

```csharp
ICamIpcNestingPart GetPart(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNestingPart](CAMIPC.GeomModel.ICamIpcNestingPart.md)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_GetPlacement_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPlacement\(int, ref TExecuteContext\)

```csharp
ICamIpcNestingPlacement GetPlacement(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNestingPlacement](CAMIPC.GeomModel.ICamIpcNestingPlacement.md)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_GetSheet_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSheet\(int, ref TExecuteContext\)

```csharp
ICamIpcNestingSheet GetSheet(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNestingSheet](CAMIPC.GeomModel.ICamIpcNestingSheet.md)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_RemoveSheet_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> RemoveSheet\(int, ref TExecuteContext\)

```csharp
void RemoveSheet(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_Run_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> Run\(bool, ref TExecuteContext\)

```csharp
void Run(bool AutoAddSheets, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AutoAddSheets` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcNesting_RunSheet_System_Int32_System_Boolean_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> RunSheet\(int, bool, bool, ref TExecuteContext\)

```csharp
void RunSheet(int SheetIndex, bool KeepPlaced, bool AutoAddSheets, ref TExecuteContext ExecuteContext)
```

#### Parameters

`SheetIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`KeepPlaced` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`AutoAddSheets` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

