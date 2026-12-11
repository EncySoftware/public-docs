# <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem"></a> Interface ICamApiDriveFaceModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("4795B4DB-C009-4A6F-8A0F-DC769841E2F1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiDriveFaceModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_AlternateFrontSide"></a> AlternateFrontSide

```csharp
bool AlternateFrontSide { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_AlternateStreamlines"></a> AlternateStreamlines

```csharp
bool AlternateStreamlines { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_CurvesDistribution"></a> CurvesDistribution

```csharp
TModelFormerCurveDistribution CurvesDistribution { get; set; }
```

#### Property Value

 [TModelFormerCurveDistribution](CAMAPI.ModelFormerTypes.TModelFormerCurveDistribution.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_Face_System_Int32_"></a> Face\[int\]

```csharp
ICamApiFace Face[int Index] { get; }
```

#### Property Value

 [ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_FacesCount"></a> FacesCount

```csharp
int FacesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_IgnoreHoles"></a> IgnoreHoles

```csharp
bool IgnoreHoles { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_StepAmount"></a> StepAmount

```csharp
double StepAmount { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_StepMethod"></a> StepMethod

```csharp
TModelFormerParallelStepMethod StepMethod { get; set; }
```

#### Property Value

 [TModelFormerParallelStepMethod](CAMAPI.ModelFormerTypes.TModelFormerParallelStepMethod.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_AddFace_System_String_"></a> AddFace\(string\)

```csharp
void AddFace(string FaceFullName)
```

#### Parameters

`FaceFullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem_DeleteFace_System_Int32_"></a> DeleteFace\(int\)

```csharp
void DeleteFace(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

