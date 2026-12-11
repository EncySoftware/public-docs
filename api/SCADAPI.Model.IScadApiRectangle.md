# <a id="SCADAPI_Model_IScadApiRectangle"></a> Interface IScadApiRectangle

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F121BB82-27A9-44DA-B8AA-83E061A685FB")]
public interface IScadApiRectangle
```

## Methods

### <a id="SCADAPI_Model_IScadApiRectangle_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiRectangleInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiRectangleInfo](SCADAPI.Model.TScadApiRectangleInfo.md)

### <a id="SCADAPI_Model_IScadApiRectangle_GetSide_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetSide\(int, out TResultStatus\)

```csharp
IScadApiObject GetSide(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiRectangle_SetGeometry_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(double, double, double, double, double, out TResultStatus\)

```csharp
void SetGeometry(double X, double Y, double Width, double Height, double Angle, out TResultStatus Status)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

