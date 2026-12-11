# <a id="SCADAPI_Model_IScadApiFunctionProfile"></a> Interface IScadApiFunctionProfile

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("FE8AE651-2659-4660-8EDC-EDB2CFB27234")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiFunctionProfile
```

## Methods

### <a id="SCADAPI_Model_IScadApiFunctionProfile_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiFunctionProfileInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiFunctionProfileInfo](SCADAPI.Model.TScadApiFunctionProfileInfo.md)

### <a id="SCADAPI_Model_IScadApiFunctionProfile_GetPoint_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetPoint\(int, out TResultStatus\)

```csharp
TST2DPoint GetPoint(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_Model_IScadApiFunctionProfile_SetGeometry_System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(string, string, double, double, int, bool, double, double, double, out TResultStatus\)

```csharp
void SetGeometry(string ExpressionX, string ExpressionY, double ArgumentMinimum, double ArgumentMaximum, int Steps, bool Polar, double InsertX, double InsertY, double Rotation, out TResultStatus Status)
```

#### Parameters

`ExpressionX` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExpressionY` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ArgumentMinimum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ArgumentMaximum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Steps` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Polar` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`InsertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InsertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

