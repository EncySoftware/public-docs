# <a id="CADAPI_Feature_ICadApiRevolveFeature"></a> Interface ICadApiRevolveFeature

Namespace: [CADAPI.Feature](CADAPI.Feature.md)  
Assembly: CADAPI.Feature.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("0C449992-93B4-4F2A-968B-D00BA141E97E")]
public interface ICadApiRevolveFeature
```

## Properties

### <a id="CADAPI_Feature_ICadApiRevolveFeature_Angle"></a> Angle

```csharp
double Angle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_Feature_ICadApiRevolveFeature_BodyId"></a> BodyId

```csharp
string BodyId { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_Feature_ICadApiRevolveFeature_Caption"></a> Caption

```csharp
string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_Feature_ICadApiRevolveFeature_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_Feature_ICadApiRevolveFeature_Operation"></a> Operation

```csharp
TCadApiBooleanOperation Operation { get; set; }
```

#### Property Value

 [TCadApiBooleanOperation](CADAPI.Feature.TCadApiBooleanOperation.md)

### <a id="CADAPI_Feature_ICadApiRevolveFeature_TypeId"></a> TypeId

```csharp
string TypeId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CADAPI_Feature_ICadApiRevolveFeature_GetAxisDirection_System_Double__System_Double__System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetAxisDirection\(out double, out double, out double, out TResultStatus\)

```csharp
void GetAxisDirection(out double X, out double Y, out double Z, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Feature_ICadApiRevolveFeature_GetAxisPoint_System_Double__System_Double__System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetAxisPoint\(out double, out double, out double, out TResultStatus\)

```csharp
void GetAxisPoint(out double X, out double Y, out double Z, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Feature_ICadApiRevolveFeature_SetAxisDirection_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetAxisDirection\(double, double, double, out TResultStatus\)

```csharp
void SetAxisDirection(double X, double Y, double Z, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Feature_ICadApiRevolveFeature_SetAxisPoint_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetAxisPoint\(double, double, double, out TResultStatus\)

```csharp
void SetAxisPoint(double X, double Y, double Z, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

