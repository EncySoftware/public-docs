# <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList"></a> Interface ICamIpcFeedPointList

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("958A4B7E-E9F7-4E09-9E22-B4AE4ECDE9F7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcFeedPointList
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_FeedRateChangeType_System_Int32_"></a> FeedRateChangeType\[int\]

```csharp
TModelFormerFeedRateChangeType FeedRateChangeType[int Index] { get; set; }
```

#### Property Value

 [TModelFormerFeedRateChangeType](CAMAPI.ModelFormerTypes.TModelFormerFeedRateChangeType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_FeedRatePercentage_System_Int32_"></a> FeedRatePercentage\[int\]

```csharp
int FeedRatePercentage[int Index] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_FeedType_System_Int32_"></a> FeedType\[int\]

```csharp
TModelFormerFeedType FeedType[int Index] { get; set; }
```

#### Property Value

 [TModelFormerFeedType](CAMAPI.ModelFormerTypes.TModelFormerFeedType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_Length_System_Int32_"></a> Length\[int\]

```csharp
double Length[int Index] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_Position_System_Int32_"></a> Position\[int\]

```csharp
TST3DPoint Position[int Index] { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_TCenter_System_Int32_"></a> TCenter\[int\]

```csharp
double TCenter[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_TEnd_System_Int32_"></a> TEnd\[int\]

```csharp
double TEnd[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_TStart_System_Int32_"></a> TStart\[int\]

```csharp
double TStart[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_AddFeedPoint_STTypes_TST3DPoint_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddFeedPoint\(TST3DPoint, double, ref TExecuteContext\)

```csharp
int AddFeedPoint(TST3DPoint Position, double Length, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Position` [TST3DPoint](STTypes.TST3DPoint.md)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_Clear_CAMIPC_ExecuteContext_TExecuteContext__"></a> Clear\(ref TExecuteContext\)

```csharp
void Clear(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFeedPointList_RemoveFeedPoint_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> RemoveFeedPoint\(int, ref TExecuteContext\)

```csharp
void RemoveFeedPoint(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

