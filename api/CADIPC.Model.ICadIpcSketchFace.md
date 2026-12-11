# <a id="CADIPC_Model_ICadIpcSketchFace"></a> Interface ICadIpcSketchFace

Namespace: [CADIPC.Model](CADIPC.Model.md)  
Assembly: CADIPC.Model.dll  

```csharp
[Guid("4F8E2C91-7A36-4D05-BC28-5E1A9F6B3D70")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICadIpcSketchFace
```

## Methods

### <a id="CADIPC_Model_ICadIpcSketchFace_GetArea_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetArea\(ref TExecuteContext\)

```csharp
double GetArea(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_Model_ICadIpcSketchFace_GetBaseZ_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBaseZ\(ref TExecuteContext\)

```csharp
double GetBaseZ(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_Model_ICadIpcSketchFace_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Model_ICadIpcSketchFace_GetSegment_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSegment\(int, ref TExecuteContext\)

```csharp
ICadIpcSegment GetSegment(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)

### <a id="CADIPC_Model_ICadIpcSketchFace_GetSegmentCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSegmentCount\(ref TExecuteContext\)

```csharp
int GetSegmentCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

