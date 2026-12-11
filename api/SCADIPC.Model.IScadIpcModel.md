# <a id="SCADIPC_Model_IScadIpcModel"></a> Interface IScadIpcModel

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("4731F183-3788-5F91-82CF-EA0B3EBDD684")]
public interface IScadIpcModel
```

## Methods

### <a id="SCADIPC_Model_IScadIpcModel_AcceptExport_CAMIPC_ExecuteContext_TExecuteContext__"></a> AcceptExport\(ref TExecuteContext\)

```csharp
void AcceptExport(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcModel_AddPlane_System_String_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddPlane\(string, TST3DMatrix, ref TExecuteContext\)

```csharp
IScadIpcPlane AddPlane(string Name, TST3DMatrix Matrix, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)

### <a id="SCADIPC_Model_IScadIpcModel_AddSpaceCurve_SCADIPC_Model_IScadIpcSpaceCurveChain_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddSpaceCurve\(IScadIpcSpaceCurveChain, ref TExecuteContext\)

```csharp
IScadIpcSpaceCurve AddSpaceCurve(IScadIpcSpaceCurveChain Chain, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Chain` [IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)

### <a id="SCADIPC_Model_IScadIpcModel_AddSpaceCurveSegment_SCADIPC_Model_IScadIpcSpaceCurveSegment_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddSpaceCurveSegment\(IScadIpcSpaceCurveSegment, ref TExecuteContext\)

```csharp
IScadIpcSpaceCurve AddSpaceCurveSegment(IScadIpcSpaceCurveSegment Segment, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Segment` [IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)

### <a id="SCADIPC_Model_IScadIpcModel_CopyPlane_System_Int64_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CopyPlane\(long, string, ref TExecuteContext\)

```csharp
IScadIpcPlane CopyPlane(long PlaneId, string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)

### <a id="SCADIPC_Model_IScadIpcModel_CreateSpaceCurveChain_System_String_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateSpaceCurveChain\(string, double, ref TExecuteContext\)

```csharp
IScadIpcSpaceCurveChain CreateSpaceCurveChain(string Name, double Tolerance, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)

### <a id="SCADIPC_Model_IScadIpcModel_CreateSpaceCurveSegment_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateSpaceCurveSegment\(string, ref TExecuteContext\)

```csharp
IScadIpcSpaceCurveSegment CreateSpaceCurveSegment(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)

### <a id="SCADIPC_Model_IScadIpcModel_CreateSpaceCurveSpan_System_String_System_Int64_System_Double_System_Double_System_Boolean_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateSpaceCurveSpan\(string, long, double, double, bool, bool, ref TExecuteContext\)

```csharp
IScadIpcSpaceCurve CreateSpaceCurveSpan(string Name, long SourceId, double StartLengthFraction, double EndLengthFraction, bool StartAtKnot, bool EndAtKnot, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SourceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`StartLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`EndAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)

### <a id="SCADIPC_Model_IScadIpcModel_DeletePlane_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeletePlane\(long, ref TExecuteContext\)

```csharp
void DeletePlane(long PlaneId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcModel_DeleteSpaceCurve_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteSpaceCurve\(long, ref TExecuteContext\)

```csharp
void DeleteSpaceCurve(long Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcModel_FindBlockDefinition_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindBlockDefinition\(string, ref TExecuteContext\)

```csharp
IScadIpcBlockDefinition FindBlockDefinition(string TypeGuid, ref TExecuteContext ExecuteContext)
```

#### Parameters

`TypeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)

### <a id="SCADIPC_Model_IScadIpcModel_FindPlane_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindPlane\(long, ref TExecuteContext\)

```csharp
IScadIpcPlane FindPlane(long Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)

### <a id="SCADIPC_Model_IScadIpcModel_FindSpaceCurve_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindSpaceCurve\(long, ref TExecuteContext\)

```csharp
IScadIpcSpaceCurve FindSpaceCurve(long Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)

### <a id="SCADIPC_Model_IScadIpcModel_GetExportMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExportMode\(ref TExecuteContext\)

```csharp
TScadApiExportMode GetExportMode(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

### <a id="SCADIPC_Model_IScadIpcModel_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiModelInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiModelInfo](SCADAPI.Model.TScadApiModelInfo.md)

### <a id="SCADIPC_Model_IScadIpcModel_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcModel_GetPlane_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPlane\(int, ref TExecuteContext\)

```csharp
IScadIpcPlane GetPlane(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)

### <a id="SCADIPC_Model_IScadIpcModel_GetSpaceCurve_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSpaceCurve\(int, ref TExecuteContext\)

```csharp
IScadIpcSpaceCurve GetSpaceCurve(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)

### <a id="SCADIPC_Model_IScadIpcModel_GetSpaceCurveCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSpaceCurveCount\(ref TExecuteContext\)

```csharp
int GetSpaceCurveCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_Model_IScadIpcModel_ImportDxf_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportDxf\(string, ref TExecuteContext\)

```csharp
void ImportDxf(string FilePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcModel_LoadBlockDefinition_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> LoadBlockDefinition\(string, ref TExecuteContext\)

```csharp
IScadIpcBlockDefinition LoadBlockDefinition(string TypeGuid, ref TExecuteContext ExecuteContext)
```

#### Parameters

`TypeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)

### <a id="SCADIPC_Model_IScadIpcModel_MovePlane_System_Int64_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> MovePlane\(long, int, ref TExecuteContext\)

```csharp
void MovePlane(long PlaneId, int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcModel_SetExportMode_SCADAPI_Model_TScadApiExportMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetExportMode\(TScadApiExportMode, ref TExecuteContext\)

```csharp
void SetExportMode(TScadApiExportMode Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcModel_UpdateGeometry_CAMIPC_ExecuteContext_TExecuteContext__"></a> UpdateGeometry\(ref TExecuteContext\)

```csharp
void UpdateGeometry(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

