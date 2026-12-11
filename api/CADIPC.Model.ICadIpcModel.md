# <a id="CADIPC_Model_ICadIpcModel"></a> Interface ICadIpcModel

Namespace: [CADIPC.Model](CADIPC.Model.md)  
Assembly: CADIPC.Model.dll  

```csharp
[Guid("EBDA3BFA-0093-4814-9C99-6EEE41C3749A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICadIpcModel
```

## Methods

### <a id="CADIPC_Model_ICadIpcModel_AddChamfer_CAMAPI_Generic_List_IListString_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddChamfer\(IListString, double, ref TExecuteContext\)

```csharp
ICadIpcChamferFeature AddChamfer(IListString EdgeIds, double Size, ref TExecuteContext ExecuteContext)
```

#### Parameters

`EdgeIds` [IListString](CAMAPI.Generic.List.IListString.md)

`Size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md)

### <a id="CADIPC_Model_ICadIpcModel_AddDraft_CAMAPI_Generic_List_IListString_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddDraft\(IListString, double, ref TExecuteContext\)

```csharp
ICadIpcDraftFeature AddDraft(IListString FaceIds, double Angle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FaceIds` [IListString](CAMAPI.Generic.List.IListString.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md)

### <a id="CADIPC_Model_ICadIpcModel_AddExtrude_CADIPC_Model_ICadIpcSketchFace_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddExtrude\(ICadIpcSketchFace, double, ref TExecuteContext\)

```csharp
ICadIpcExtrudeFeature AddExtrude(ICadIpcSketchFace Face, double Depth, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Face` [ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)

`Depth` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)

### <a id="CADIPC_Model_ICadIpcModel_AddFillet_CAMAPI_Generic_List_IListString_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddFillet\(IListString, double, ref TExecuteContext\)

```csharp
ICadIpcFilletFeature AddFillet(IListString EdgeIds, double Radius, ref TExecuteContext ExecuteContext)
```

#### Parameters

`EdgeIds` [IListString](CAMAPI.Generic.List.IListString.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md)

### <a id="CADIPC_Model_ICadIpcModel_AddRevolve_CADIPC_Model_ICadIpcSketchFace_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddRevolve\(ICadIpcSketchFace, double, double, double, double, double, double, double, ref TExecuteContext\)

```csharp
ICadIpcRevolveFeature AddRevolve(ICadIpcSketchFace Face, double AxisX, double AxisY, double AxisZ, double DirX, double DirY, double DirZ, double Angle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Face` [ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)

`AxisX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`AxisY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`AxisZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`DirX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`DirY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`DirZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)

### <a id="CADIPC_Model_ICadIpcModel_AddSketch_System_Int32_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddSketch\(int, double, ref TExecuteContext\)

```csharp
ICadIpcSketch AddSketch(int NormalAxis, double Offset, ref TExecuteContext ExecuteContext)
```

#### Parameters

`NormalAxis` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Offset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)

### <a id="CADIPC_Model_ICadIpcModel_AddSketchOnFace_CADIPC_Body_ICadIpcFace_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddSketchOnFace\(ICadIpcFace, ref TExecuteContext\)

```csharp
ICadIpcSketch AddSketchOnFace(ICadIpcFace Face, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Face` [ICadIpcFace](CADIPC.Body.ICadIpcFace.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)

### <a id="CADIPC_Model_ICadIpcModel_GetBody_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBody\(int, ref TExecuteContext\)

```csharp
ICadIpcBody GetBody(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcBody](CADIPC.Body.ICadIpcBody.md)

### <a id="CADIPC_Model_ICadIpcModel_GetBodyCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBodyCount\(ref TExecuteContext\)

```csharp
int GetBodyCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_Model_ICadIpcModel_GetCamFaceFullNames_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCamFaceFullNames\(string, ref TExecuteContext\)

```csharp
IListString GetCamFaceFullNames(string FaceId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FaceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CADIPC_Model_ICadIpcModel_GetFace_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFace\(string, ref TExecuteContext\)

```csharp
ICadIpcFace GetFace(string FaceId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FaceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcFace](CADIPC.Body.ICadIpcFace.md)

### <a id="CADIPC_Model_ICadIpcModel_GetFeature_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFeature\(int, ref TExecuteContext\)

```csharp
ICadIpcFeature GetFeature(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)

### <a id="CADIPC_Model_ICadIpcModel_GetFeatureCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFeatureCount\(ref TExecuteContext\)

```csharp
int GetFeatureCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_Model_ICadIpcModel_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Model_ICadIpcModel_GetSketch_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSketch\(int, ref TExecuteContext\)

```csharp
ICadIpcSketch GetSketch(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)

### <a id="CADIPC_Model_ICadIpcModel_GetSketchCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSketchCount\(ref TExecuteContext\)

```csharp
int GetSketchCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_Model_ICadIpcModel_Save_CAMIPC_ExecuteContext_TExecuteContext__"></a> Save\(ref TExecuteContext\)

```csharp
void Save(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

