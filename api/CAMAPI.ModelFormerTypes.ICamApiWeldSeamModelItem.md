# <a id="CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem"></a> Interface ICamApiWeldSeamModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B6DE212B-8AE3-4C18-9A35-99E2E78F3184")]
public interface ICamApiWeldSeamModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem_MultipassOverrideEnabled"></a> MultipassOverrideEnabled

```csharp
bool MultipassOverrideEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem_PassesCount"></a> PassesCount

```csharp
int PassesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem_AddPass_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddPass\(double, double, double, out TResultStatus\)

```csharp
void AddPass(double AxialOffset, double SideOffset, double LeanOffset, out TResultStatus ResultStatus)
```

#### Parameters

`AxialOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SideOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`LeanOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem_ClearPasses_CAMAPI_ResultStatus_TResultStatus__"></a> ClearPasses\(out TResultStatus\)

```csharp
void ClearPasses(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem_DeletePass_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> DeletePass\(int, out TResultStatus\)

```csharp
void DeletePass(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem_GetPass_System_Int32_System_Double__System_Double__System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetPass\(int, out double, out double, out double, out TResultStatus\)

```csharp
void GetPass(int Index, out double AxialOffset, out double SideOffset, out double LeanOffset, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AxialOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SideOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`LeanOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem_SetPass_System_Int32_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetPass\(int, double, double, double, out TResultStatus\)

```csharp
void SetPass(int Index, double AxialOffset, double SideOffset, double LeanOffset, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AxialOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SideOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`LeanOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

