# <a id="CADIPC_Model_ICadIpcSketchContour"></a> Interface ICadIpcSketchContour

Namespace: [CADIPC.Model](CADIPC.Model.md)  
Assembly: CADIPC.Model.dll  

```csharp
[Guid("2B7D43E6-95C1-4A08-B3F7-8E5C1D92A640")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICadIpcSketchContour
```

## Methods

### <a id="CADIPC_Model_ICadIpcSketchContour_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Model_ICadIpcSketchContour_GetSegment_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSegment\(int, ref TExecuteContext\)

```csharp
ICadIpcSegment GetSegment(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)

### <a id="CADIPC_Model_ICadIpcSketchContour_GetSegmentCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSegmentCount\(ref TExecuteContext\)

```csharp
int GetSegmentCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

