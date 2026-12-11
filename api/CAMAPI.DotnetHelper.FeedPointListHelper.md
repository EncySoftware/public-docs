# <a id="CAMAPI_DotnetHelper_FeedPointListHelper"></a> Class FeedPointListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)

```csharp
public static class FeedPointListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FeedPointListHelper](CAMAPI.DotnetHelper.FeedPointListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_AddFeedPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__STTypes_TST3DPoint_System_Double_"></a> AddFeedPoint\(ComWrapper<ICamApiFeedPointList\>, TST3DPoint, double\)

Add a new empty feed point and return its index in the list

```csharp
public static int AddFeedPoint(this ComWrapper<ICamApiFeedPointList> feedPointListCom, TST3DPoint position, double length)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`position` [TST3DPoint](STTypes.TST3DPoint.md)

`length` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__"></a> Clear\(ComWrapper<ICamApiFeedPointList\>\)

Clear all feed points from the list

```csharp
public static void Clear(this ComWrapper<ICamApiFeedPointList> feedPointListCom)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__"></a> Count\(ComWrapper<ICamApiFeedPointList\>\)

Count of points in the list

```csharp
public static int Count(this ComWrapper<ICamApiFeedPointList> feedPointListCom)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_GetFeedRateChangeType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_"></a> GetFeedRateChangeType\(ComWrapper<ICamApiFeedPointList\>, int\)

Get feed rate change type for the curve with this feed point

```csharp
public static TModelFormerFeedRateChangeType GetFeedRateChangeType(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TModelFormerFeedRateChangeType](CAMAPI.ModelFormerTypes.TModelFormerFeedRateChangeType.md)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_GetFeedRatePercentage_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_"></a> GetFeedRatePercentage\(ComWrapper<ICamApiFeedPointList\>, int\)

Percentage of the feed rate at the curve. Value from 0 to 100.

```csharp
public static int GetFeedRatePercentage(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_GetFeedType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_"></a> GetFeedType\(ComWrapper<ICamApiFeedPointList\>, int\)

Get feed type at the index

```csharp
public static TModelFormerFeedType GetFeedType(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TModelFormerFeedType](CAMAPI.ModelFormerTypes.TModelFormerFeedType.md)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_GetLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_"></a> GetLength\(ComWrapper<ICamApiFeedPointList\>, int\)

Get the length of the curve with this feed point

```csharp
public static double GetLength(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_GetPosition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_"></a> GetPosition\(ComWrapper<ICamApiFeedPointList\>, int\)

Get center point position at the index

```csharp
public static TST3DPoint GetPosition(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_RemoveFeedPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_"></a> RemoveFeedPoint\(ComWrapper<ICamApiFeedPointList\>, int\)

Remove feed point at the index

```csharp
public static void RemoveFeedPoint(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_SetFeedRateChangeType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_CAMAPI_ModelFormerTypes_TModelFormerFeedRateChangeType_"></a> SetFeedRateChangeType\(ComWrapper<ICamApiFeedPointList\>, int, TModelFormerFeedRateChangeType\)

Set feed rate change type for the curve with this feed point

```csharp
public static void SetFeedRateChangeType(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index, TModelFormerFeedRateChangeType value)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [TModelFormerFeedRateChangeType](CAMAPI.ModelFormerTypes.TModelFormerFeedRateChangeType.md)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_SetFeedRatePercentage_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_System_Int32_"></a> SetFeedRatePercentage\(ComWrapper<ICamApiFeedPointList\>, int, int\)

Set percentage of the feed rate at the curve. Value from 0 to 100.

```csharp
public static void SetFeedRatePercentage(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index, int value)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_SetFeedType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_CAMAPI_ModelFormerTypes_TModelFormerFeedType_"></a> SetFeedType\(ComWrapper<ICamApiFeedPointList\>, int, TModelFormerFeedType\)

Set feed type at the index

```csharp
public static void SetFeedType(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index, TModelFormerFeedType value)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [TModelFormerFeedType](CAMAPI.ModelFormerTypes.TModelFormerFeedType.md)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_SetLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_System_Double_"></a> SetLength\(ComWrapper<ICamApiFeedPointList\>, int, double\)

Set the length of the curve with this feed point

```csharp
public static void SetLength(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index, double value)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_SetPosition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_STTypes_TST3DPoint_"></a> SetPosition\(ComWrapper<ICamApiFeedPointList\>, int, TST3DPoint\)

Set the center point position at the index

```csharp
public static void SetPosition(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index, TST3DPoint value)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_TCenter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_"></a> TCenter\(ComWrapper<ICamApiFeedPointList\>, int\)

Get the end center of the curve for the feed point at the index

```csharp
public static double TCenter(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_TEnd_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_"></a> TEnd\(ComWrapper<ICamApiFeedPointList\>, int\)

Get the end parameter of the curve for the feed point at the index

```csharp
public static double TEnd(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeedPointListHelper_TStart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFeedPointList__System_Int32_"></a> TStart\(ComWrapper<ICamApiFeedPointList\>, int\)

Get the start parameter of the curve for the feed point at the index

```csharp
public static double TStart(this ComWrapper<ICamApiFeedPointList> feedPointListCom, int index)
```

#### Parameters

`feedPointListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

