# <a id="SCADAPI_Model_IScadApiSpline"></a> Interface IScadApiSpline

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("36137590-2BA2-4E31-82B9-9DB4716033AA")]
public interface IScadApiSpline
```

## Methods

### <a id="SCADAPI_Model_IScadApiSpline_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiSplineInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSplineInfo](SCADAPI.Model.TScadApiSplineInfo.md)

### <a id="SCADAPI_Model_IScadApiSpline_GetPoint_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetPoint\(int, out TResultStatus\)

```csharp
TST2DPoint GetPoint(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_Model_IScadApiSpline_SetGeometry_SCADAPI_Model_IScadApiSplineGeometry_System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(IScadApiSplineGeometry, bool, double, double, double, out TResultStatus\)

```csharp
void SetGeometry(IScadApiSplineGeometry Geometry, bool Closed, double ApproximationTolerance, double InAngle, double OutAngle, out TResultStatus Status)
```

#### Parameters

`Geometry` [IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)

`Closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ApproximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`OutAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

