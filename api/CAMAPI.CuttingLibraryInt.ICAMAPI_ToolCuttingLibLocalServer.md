# <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer"></a> Interface ICAMAPI\_ToolCuttingLibLocalServer

Namespace: [CAMAPI.CuttingLibraryInt](CAMAPI.CuttingLibraryInt.md)  
Assembly: CAMAPI.CuttingLibraryInt.dll  

```csharp
[Guid("E65C3498-6457-4AA7-B5B7-F148CC9E7C9F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPI_ToolCuttingLibLocalServer
```

## Properties

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_LibsInfoList"></a> LibsInfoList

```csharp
ICAMAPI_LibInfoArray LibsInfoList { get; set; }
```

#### Property Value

 [ICAMAPI\_LibInfoArray](CAMAPI.CuttingLibraryInt.ICAMAPI\_LibInfoArray.md)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_SelectedLib"></a> SelectedLib

```csharp
ICAMAPI_LibInfo SelectedLib { get; set; }
```

#### Property Value

 [ICAMAPI\_LibInfo](CAMAPI.CuttingLibraryInt.ICAMAPI\_LibInfo.md)

## Methods

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_BrandCount"></a> BrandCount\(\)

```csharp
int BrandCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_CoatingCount"></a> CoatingCount\(\)

```csharp
int CoatingCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_CoatingMethodCount"></a> CoatingMethodCount\(\)

```csharp
int CoatingMethodCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_CoolantCount"></a> CoolantCount\(\)

```csharp
int CoolantCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_CreateUserLibrary_System_String_"></a> CreateUserLibrary\(string\)

```csharp
bool CreateUserLibrary(string FilePath)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_CutMethodsCategoryCount"></a> CutMethodsCategoryCount\(\)

```csharp
int CutMethodsCategoryCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_CutMethodsCount"></a> CutMethodsCount\(\)

```csharp
int CutMethodsCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_DeleteLibrary_System_String_"></a> DeleteLibrary\(string\)

```csharp
bool DeleteLibrary(string FilePath)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetBrandByGrade_System_Int32_"></a> GetBrandByGrade\(int\)

```csharp
int GetBrandByGrade(int GradeInd)
```

#### Parameters

`GradeInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetBrandID_System_Int32_"></a> GetBrandID\(int\)

```csharp
int GetBrandID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetBrandName_System_Int32_"></a> GetBrandName\(int\)

```csharp
string GetBrandName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCategoryNameOfCutMethod_System_Int32_"></a> GetCategoryNameOfCutMethod\(int\)

```csharp
string GetCategoryNameOfCutMethod(int CutMethodInd)
```

#### Parameters

`CutMethodInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCoatingByGrade_System_Int32_"></a> GetCoatingByGrade\(int\)

```csharp
string GetCoatingByGrade(int GradeInd)
```

#### Parameters

`GradeInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCoatingID_System_Int32_"></a> GetCoatingID\(int\)

```csharp
int GetCoatingID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCoatingMethodByGrade_System_Int32_"></a> GetCoatingMethodByGrade\(int\)

```csharp
string GetCoatingMethodByGrade(int GradeInd)
```

#### Parameters

`GradeInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCoatingMethodID_System_Int32_"></a> GetCoatingMethodID\(int\)

```csharp
int GetCoatingMethodID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCoatingMethodName_System_Int32_"></a> GetCoatingMethodName\(int\)

```csharp
string GetCoatingMethodName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCoatingName_System_Int32_"></a> GetCoatingName\(int\)

```csharp
string GetCoatingName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCoolantID_System_Int32_"></a> GetCoolantID\(int\)

```csharp
int GetCoolantID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCoolantName_System_Int32_"></a> GetCoolantName\(int\)

```csharp
string GetCoolantName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCurrentPropFile"></a> GetCurrentPropFile\(\)

```csharp
string GetCurrentPropFile()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCutMethods"></a> GetCutMethods\(\)

```csharp
ICAMAPI_CutMethodsInfoArray GetCutMethods()
```

#### Returns

 [ICAMAPI\_CutMethodsInfoArray](CAMAPI.CuttingLibraryInt.ICAMAPI\_CutMethodsInfoArray.md)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCutMethodsCategoryID_System_Int32_"></a> GetCutMethodsCategoryID\(int\)

```csharp
int GetCutMethodsCategoryID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCutMethodsCategoryName_System_Int32_"></a> GetCutMethodsCategoryName\(int\)

```csharp
string GetCutMethodsCategoryName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCutMethodsID_System_Int32_"></a> GetCutMethodsID\(int\)

```csharp
int GetCutMethodsID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetCutMethodsName_System_Int32_"></a> GetCutMethodsName\(int\)

```csharp
string GetCutMethodsName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetGradeGUID_System_Int32_"></a> GetGradeGUID\(int\)

```csharp
string GetGradeGUID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetGradeName_System_Int32_"></a> GetGradeName\(int\)

```csharp
string GetGradeName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetGradeNameByBrand_System_Int32_System_Int32_System_String__"></a> GetGradeNameByBrand\(int, int, out string\)

```csharp
bool GetGradeNameByBrand(int Ind, int BrandFilterInd, out string Name)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`BrandFilterInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetISOGroupTypeByName_System_String_"></a> GetISOGroupTypeByName\(string\)

```csharp
TMatISOGroupTypes GetISOGroupTypeByName(string ISOName)
```

#### Parameters

`ISOName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMatISOGroupTypes](CAMAPI.CuttingLibraryInt.TMatISOGroupTypes.md)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetISOMatName_CAMAPI_CuttingLibraryInt_TMatISOGroupTypes_"></a> GetISOMatName\(TMatISOGroupTypes\)

```csharp
string GetISOMatName(TMatISOGroupTypes ISOGroup)
```

#### Parameters

`ISOGroup` [TMatISOGroupTypes](CAMAPI.CuttingLibraryInt.TMatISOGroupTypes.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetISOSubgroupID_System_Int32_"></a> GetISOSubgroupID\(int\)

```csharp
int GetISOSubgroupID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetISOSubgroupName_System_Int32_"></a> GetISOSubgroupName\(int\)

```csharp
string GetISOSubgroupName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetIsWorkpieceMaterialCategory_System_Int32_"></a> GetIsWorkpieceMaterialCategory\(int\)

```csharp
bool GetIsWorkpieceMaterialCategory(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetMillFeedSpeed_System_Int32_System_Int32_System_Int32_System_String_System_Double_System_Double_System_Int32_System_Double_System_Double_System_Double__System_Double__"></a> GetMillFeedSpeed\(int, int, int, string, double, double, int, double, double, out double, out double\)

```csharp
bool GetMillFeedSpeed(int CutMethodInd, int WorkMatInd, int ToolMatType, string ToolGradeID, double Diam, double Len, int Construction, double Depth, double Step, out double Feed, out double Speed)
```

#### Parameters

`CutMethodInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`WorkMatInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ToolMatType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ToolGradeID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Diam` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Len` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Construction` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Depth` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Feed` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Speed` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetMillMachiningDataValues_System_Int32_System_Int32__System_Int32__System_Int32__System_String__System_Int32__System_Double__System_Double__System_Int32__System_Double__System_Double__System_Double__System_Double__"></a> GetMillMachiningDataValues\(int, out int, out int, out int, out string, out int, out double, out double, out int, out double, out double, out double, out double\)

```csharp
void GetMillMachiningDataValues(int Ind, out int ID, out int CutMethod, out int WorkMaterial, out string GradeGUID, out int Coolant, out double Diameter, out double Length, out int Construction, out double Depth, out double Step, out double Speed, out double Feed)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`CutMethod` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`WorkMaterial` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`GradeGUID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Coolant` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Construction` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Depth` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Speed` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Feed` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMatSummaryAppRange_System_Int32_"></a> GetToolMatSummaryAppRange\(int\)

```csharp
string GetToolMatSummaryAppRange(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMatSummaryCoatingID_System_Int32_"></a> GetToolMatSummaryCoatingID\(int\)

```csharp
int GetToolMatSummaryCoatingID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMatSummaryCoatingMethodID_System_Int32_"></a> GetToolMatSummaryCoatingMethodID\(int\)

```csharp
int GetToolMatSummaryCoatingMethodID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMatSummaryGUID_System_Int32_"></a> GetToolMatSummaryGUID\(int\)

```csharp
string GetToolMatSummaryGUID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMatSummaryName_System_Int32_"></a> GetToolMatSummaryName\(int\)

```csharp
string GetToolMatSummaryName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMatSummary_MatID_System_Int32_"></a> GetToolMatSummary\_MatID\(int\)

```csharp
int GetToolMatSummary_MatID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMaterialByGrade_System_Int32_"></a> GetToolMaterialByGrade\(int\)

```csharp
string GetToolMaterialByGrade(int GradeInd)
```

#### Parameters

`GradeInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMaterialCategory_System_Int32_"></a> GetToolMaterialCategory\(int\)

```csharp
int GetToolMaterialCategory(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMaterialCode_System_Int32_"></a> GetToolMaterialCode\(int\)

```csharp
string GetToolMaterialCode(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMaterialID_System_Int32_"></a> GetToolMaterialID\(int\)

```csharp
int GetToolMaterialID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMaterialName_System_Int32_"></a> GetToolMaterialName\(int\)

```csharp
string GetToolMaterialName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetToolMaterials"></a> GetToolMaterials\(\)

```csharp
ICAMAPI_ToolMaterialInfoArray GetToolMaterials()
```

#### Returns

 [ICAMAPI\_ToolMaterialInfoArray](CAMAPI.CuttingLibraryInt.ICAMAPI\_ToolMaterialInfoArray.md)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetWorkpieceMaterialCategoryID_System_Int32_"></a> GetWorkpieceMaterialCategoryID\(int\)

```csharp
int GetWorkpieceMaterialCategoryID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetWorkpieceMaterialHardness_System_Int32_System_String__"></a> GetWorkpieceMaterialHardness\(int, out string\)

```csharp
double GetWorkpieceMaterialHardness(int Ind, out string Name)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetWorkpieceMaterialHardnessHB_System_Int32_"></a> GetWorkpieceMaterialHardnessHB\(int\)

```csharp
double GetWorkpieceMaterialHardnessHB(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetWorkpieceMaterialHardnessHRc_System_Int32_"></a> GetWorkpieceMaterialHardnessHRc\(int\)

```csharp
double GetWorkpieceMaterialHardnessHRc(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetWorkpieceMaterialHardnessHV_System_Int32_"></a> GetWorkpieceMaterialHardnessHV\(int\)

```csharp
double GetWorkpieceMaterialHardnessHV(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetWorkpieceMaterialID_System_Int32_"></a> GetWorkpieceMaterialID\(int\)

```csharp
int GetWorkpieceMaterialID(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetWorkpieceMaterialISOGroupType_System_Int32_"></a> GetWorkpieceMaterialISOGroupType\(int\)

```csharp
TMatISOGroupTypes GetWorkpieceMaterialISOGroupType(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TMatISOGroupTypes](CAMAPI.CuttingLibraryInt.TMatISOGroupTypes.md)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetWorkpieceMaterialISOName_System_Int32_"></a> GetWorkpieceMaterialISOName\(int\)

```csharp
string GetWorkpieceMaterialISOName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetWorkpieceMaterialIsoSubgroupInd_System_Int32_"></a> GetWorkpieceMaterialIsoSubgroupInd\(int\)

```csharp
int GetWorkpieceMaterialIsoSubgroupInd(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GetWorkpieceMaterialName_System_Int32_"></a> GetWorkpieceMaterialName\(int\)

```csharp
string GetWorkpieceMaterialName(int Ind)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_GradeCount"></a> GradeCount\(\)

```csharp
int GradeCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_ISOSubgroupCount"></a> ISOSubgroupCount\(\)

```csharp
int ISOSubgroupCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_IsISOSubgroupInISO_System_Int32_CAMAPI_CuttingLibraryInt_TMatISOGroupTypes_"></a> IsISOSubgroupInISO\(int, TMatISOGroupTypes\)

```csharp
bool IsISOSubgroupInISO(int Ind, TMatISOGroupTypes ISO)
```

#### Parameters

`Ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ISO` [TMatISOGroupTypes](CAMAPI.CuttingLibraryInt.TMatISOGroupTypes.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_LoadLibraries"></a> LoadLibraries\(\)

```csharp
bool LoadLibraries()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_LoadRootLibrary"></a> LoadRootLibrary\(\)

```csharp
bool LoadRootLibrary()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_LoadUserLibs_System_String_"></a> LoadUserLibs\(string\)

```csharp
bool LoadUserLibs(string FilePath)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_MillMachiningDatasCount"></a> MillMachiningDatasCount\(\)

```csharp
int MillMachiningDatasCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_ToolMatSummaryCount"></a> ToolMatSummaryCount\(\)

```csharp
int ToolMatSummaryCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_ToolMaterialCount"></a> ToolMaterialCount\(\)

```csharp
int ToolMaterialCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateAll"></a> UpdateAll\(\)

```csharp
void UpdateAll()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateBrands"></a> UpdateBrands\(\)

```csharp
void UpdateBrands()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateCoatingMethods"></a> UpdateCoatingMethods\(\)

```csharp
void UpdateCoatingMethods()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateCoatings"></a> UpdateCoatings\(\)

```csharp
void UpdateCoatings()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateCoolants"></a> UpdateCoolants\(\)

```csharp
void UpdateCoolants()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateCutMethods"></a> UpdateCutMethods\(\)

```csharp
void UpdateCutMethods()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateCutMethodsCategories"></a> UpdateCutMethodsCategories\(\)

```csharp
void UpdateCutMethodsCategories()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateGrades"></a> UpdateGrades\(\)

```csharp
void UpdateGrades()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateMillMachiningDatas"></a> UpdateMillMachiningDatas\(\)

```csharp
void UpdateMillMachiningDatas()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateToolMatSummary"></a> UpdateToolMatSummary\(\)

```csharp
void UpdateToolMatSummary()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateToolMaterialCategories"></a> UpdateToolMaterialCategories\(\)

```csharp
void UpdateToolMaterialCategories()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateToolMaterials"></a> UpdateToolMaterials\(\)

```csharp
void UpdateToolMaterials()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateWorkpieceMaterials_CAMAPI_CuttingLibraryInt_TMatISOGroupTypes_"></a> UpdateWorkpieceMaterials\(TMatISOGroupTypes\)

```csharp
void UpdateWorkpieceMaterials(TMatISOGroupTypes ISOGroup)
```

#### Parameters

`ISOGroup` [TMatISOGroupTypes](CAMAPI.CuttingLibraryInt.TMatISOGroupTypes.md)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_UpdateWorkpieceMaterialsTables"></a> UpdateWorkpieceMaterialsTables\(\)

```csharp
void UpdateWorkpieceMaterialsTables()
```

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolCuttingLibLocalServer_WorkpieceMaterialCount"></a> WorkpieceMaterialCount\(\)

```csharp
int WorkpieceMaterialCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

