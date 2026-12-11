# <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem"></a> Interface ICamIpcDriveFaceModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("4795B4DB-C009-4A6F-8A0F-DC769841E2F1")]
public interface ICamIpcDriveFaceModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_AlternateFrontSide"></a> AlternateFrontSide

```csharp
bool AlternateFrontSide { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_AlternateStreamlines"></a> AlternateStreamlines

```csharp
bool AlternateStreamlines { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_CurvesDistribution"></a> CurvesDistribution

```csharp
TModelFormerCurveDistribution CurvesDistribution { get; set; }
```

#### Property Value

 [TModelFormerCurveDistribution](CAMIPC.ModelFormerTypes.TModelFormerCurveDistribution.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_FacesCount"></a> FacesCount

```csharp
int FacesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_IgnoreHoles"></a> IgnoreHoles

```csharp
bool IgnoreHoles { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_StepAmount"></a> StepAmount

```csharp
double StepAmount { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_StepMethod"></a> StepMethod

```csharp
TModelFormerParallelStepMethod StepMethod { get; set; }
```

#### Property Value

 [TModelFormerParallelStepMethod](CAMIPC.ModelFormerTypes.TModelFormerParallelStepMethod.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_AddFace_System_String_"></a> AddFace\(string\)

```csharp
void AddFace(string FaceFullName)
```

#### Parameters

`FaceFullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_DeleteFace_System_Int32_"></a> DeleteFace\(int\)

```csharp
void DeleteFace(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

