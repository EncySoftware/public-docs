# <a id="SCADAPI_Model_IScadApiSplineGeometry"></a> Interface IScadApiSplineGeometry

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("7D51E56F-88B4-43E3-9F32-7451FD3E13BD")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiSplineGeometry
```

## Methods

### <a id="SCADAPI_Model_IScadApiSplineGeometry_AddPoint_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddPoint\(double, double, out TResultStatus\)

```csharp
void AddPoint(double X, double Y, out TResultStatus Status)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiSplineGeometry_Clear_CAMAPI_ResultStatus_TResultStatus__"></a> Clear\(out TResultStatus\)

```csharp
void Clear(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiSplineGeometry_GetCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetCount\(out TResultStatus\)

```csharp
int GetCount(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiSplineGeometry_GetPoint_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetPoint\(int, out TResultStatus\)

```csharp
TST2DPoint GetPoint(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

