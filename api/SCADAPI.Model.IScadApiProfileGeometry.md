# <a id="SCADAPI_Model_IScadApiProfileGeometry"></a> Interface IScadApiProfileGeometry

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("1AEBDF76-2AFB-44AD-B9BD-8D50BA724F1C")]
public interface IScadApiProfileGeometry
```

## Methods

### <a id="SCADAPI_Model_IScadApiProfileGeometry_AddArc_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddArc\(double, double, double, double, double, out TResultStatus\)

```csharp
void AddArc(double CenterX, double CenterY, double Radius, double StartAngle, double SweepAngle, out TResultStatus Status)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiProfileGeometry_AddLine_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddLine\(double, double, double, double, out TResultStatus\)

```csharp
void AddLine(double X1, double Y1, double X2, double Y2, out TResultStatus Status)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiProfileGeometry_Clear_CAMAPI_ResultStatus_TResultStatus__"></a> Clear\(out TResultStatus\)

```csharp
void Clear(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiProfileGeometry_GetCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetCount\(out TResultStatus\)

```csharp
int GetCount(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiProfileGeometry_GetSegment_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetSegment\(int, out TResultStatus\)

```csharp
TScadApiProfileSegment GetSegment(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiProfileSegment](SCADAPI.Model.TScadApiProfileSegment.md)

