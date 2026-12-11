# <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList"></a> Interface ICamApiFeedPointList

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("8535624A-113C-453F-912F-6146D24F0DED")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiFeedPointList
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_FeedRateChangeType_System_Int32_"></a> FeedRateChangeType\[int\]

```csharp
TModelFormerFeedRateChangeType FeedRateChangeType[int Index] { get; set; }
```

#### Property Value

 [TModelFormerFeedRateChangeType](CAMAPI.ModelFormerTypes.TModelFormerFeedRateChangeType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_FeedRatePercentage_System_Int32_"></a> FeedRatePercentage\[int\]

```csharp
int FeedRatePercentage[int Index] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_FeedType_System_Int32_"></a> FeedType\[int\]

```csharp
TModelFormerFeedType FeedType[int Index] { get; set; }
```

#### Property Value

 [TModelFormerFeedType](CAMAPI.ModelFormerTypes.TModelFormerFeedType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_Length_System_Int32_"></a> Length\[int\]

```csharp
double Length[int Index] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_Position_System_Int32_"></a> Position\[int\]

```csharp
TST3DPoint Position[int Index] { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_TCenter_System_Int32_"></a> TCenter\[int\]

```csharp
double TCenter[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_TEnd_System_Int32_"></a> TEnd\[int\]

```csharp
double TEnd[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_TStart_System_Int32_"></a> TStart\[int\]

```csharp
double TStart[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_AddFeedPoint_STTypes_TST3DPoint_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddFeedPoint\(TST3DPoint, double, out TResultStatus\)

```csharp
int AddFeedPoint(TST3DPoint Position, double Length, out TResultStatus ret)
```

#### Parameters

`Position` [TST3DPoint](STTypes.TST3DPoint.md)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_Clear_CAMAPI_ResultStatus_TResultStatus__"></a> Clear\(out TResultStatus\)

```csharp
void Clear(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFeedPointList_RemoveFeedPoint_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> RemoveFeedPoint\(int, out TResultStatus\)

```csharp
void RemoveFeedPoint(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

