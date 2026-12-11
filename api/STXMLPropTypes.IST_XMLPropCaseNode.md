# <a id="STXMLPropTypes_IST_XMLPropCaseNode"></a> Interface IST\_XMLPropCaseNode

Namespace: [STXMLPropTypes](STXMLPropTypes.md)  
Assembly: STXMLPropTypes.dll  

```csharp
[Guid("0C494748-E2DE-45B5-80CE-186031E9BCDB")]
public interface IST_XMLPropCaseNode : IST_XMLPropPointer
```

#### Implements

[IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

## Properties

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ActiveChild"></a> ActiveChild

```csharp
IST_XMLPropPointer ActiveChild { get; }
```

#### Property Value

 [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ActiveChildIndex"></a> ActiveChildIndex

```csharp
int ActiveChildIndex { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ActiveChildType"></a> ActiveChildType

```csharp
string ActiveChildType { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Arr_System_String_"></a> Arr\[string\]

```csharp
IST_XMLPropArray Arr[string Name] { get; }
```

#### Property Value

 [IST\_XMLPropArray](STXMLPropTypes.IST\_XMLPropArray.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Attribute_System_String_"></a> Attribute\[string\]

```csharp
string Attribute[string Name] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_AttributeBol_System_String_"></a> AttributeBol\[string\]

```csharp
bool AttributeBol[string Name] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_AttributeExists_System_String_"></a> AttributeExists\[string\]

```csharp
bool AttributeExists[string Name] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_AttributeFlt_System_String_"></a> AttributeFlt\[string\]

```csharp
double AttributeFlt[string Name] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_AttributeInt_System_String_"></a> AttributeInt\[string\]

```csharp
int AttributeInt[string Name] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_AttributesList"></a> AttributesList

```csharp
IST_XMLPropAttributesList AttributesList { get; }
```

#### Property Value

 [IST\_XMLPropAttributesList](STXMLPropTypes.IST\_XMLPropAttributesList.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Bol_System_String_"></a> Bol\[string\]

```csharp
bool Bol[string Name] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_CStr_System_String_"></a> CStr\[string\]

```csharp
string CStr[string Name] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Caption"></a> Caption

```csharp
string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Child"></a> Child

```csharp
IST_XMLPropPointer Child { get; }
```

#### Property Value

 [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_DataText"></a> DataText

```csharp
string DataText { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_DefaultValue"></a> DefaultValue

```csharp
string DefaultValue { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Descriptor"></a> Descriptor

```csharp
IST_XMLPropDescriptor Descriptor { get; }
```

#### Property Value

 [IST\_XMLPropDescriptor](STXMLPropTypes.IST\_XMLPropDescriptor.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Flt_System_String_"></a> Flt\[string\]

```csharp
double Flt[string Name] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Int_System_String_"></a> Int\[string\]

```csharp
int Int[string Name] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IsComputed"></a> IsComputed

```csharp
bool IsComputed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IsEnabled"></a> IsEnabled

```csharp
bool IsEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IsObsolete"></a> IsObsolete

```csharp
bool IsObsolete { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IsReadOnly"></a> IsReadOnly

```csharp
bool IsReadOnly { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_NodeValue"></a> NodeValue

```csharp
string NodeValue { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ParamType"></a> ParamType

```csharp
string ParamType { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Parent"></a> Parent

```csharp
IST_XMLPropPointer Parent { get; }
```

#### Property Value

 [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_PossibleChildren"></a> PossibleChildren

```csharp
IST_XMLPropArray PossibleChildren { get; }
```

#### Property Value

 [IST\_XMLPropArray](STXMLPropTypes.IST\_XMLPropArray.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_PossibleTypes_System_Int32_"></a> PossibleTypes\[int\]

```csharp
IST_XMLPropDescriptor PossibleTypes[int Index] { get; }
```

#### Property Value

 [IST\_XMLPropDescriptor](STXMLPropTypes.IST\_XMLPropDescriptor.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_PossibleTypesCount"></a> PossibleTypesCount

```csharp
int PossibleTypesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_PropEnabled_System_String_"></a> PropEnabled\[string\]

```csharp
bool PropEnabled[string Name] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_PropExists_System_String_"></a> PropExists\[string\]

```csharp
bool PropExists[string Name] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Ptr_System_String_"></a> Ptr\[string\]

```csharp
IST_XMLPropPointer Ptr[string Name] { get; }
```

#### Property Value

 [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_RawAttribute_System_String_"></a> RawAttribute\[string\]

```csharp
string RawAttribute[string Name] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_SaveToFileMark"></a> SaveToFileMark

```csharp
bool SaveToFileMark { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Sibling"></a> Sibling

```csharp
IST_XMLPropPointer Sibling { get; }
```

#### Property Value

 [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_SimpleType"></a> SimpleType

```csharp
TSTSimplePropType SimpleType { get; }
```

#### Property Value

 [TSTSimplePropType](STXMLPropTypes.TSTSimplePropType.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Str_System_String_"></a> Str\[string\]

```csharp
string Str[string Name] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_UpdateCount"></a> UpdateCount

```csharp
int UpdateCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_UpdateStamp"></a> UpdateStamp

```csharp
ulong UpdateStamp { get; }
```

#### Property Value

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Updated"></a> Updated

```csharp
bool Updated { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ValueAsBoolean"></a> ValueAsBoolean

```csharp
bool ValueAsBoolean { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ValueAsCalculatedString"></a> ValueAsCalculatedString

```csharp
string ValueAsCalculatedString { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ValueAsDouble"></a> ValueAsDouble

```csharp
double ValueAsDouble { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ValueAsInteger"></a> ValueAsInteger

```csharp
int ValueAsInteger { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ValueAsString"></a> ValueAsString

```csharp
string ValueAsString { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Version"></a> Version

```csharp
int Version { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_AddEventsHandler_System_String_STXMLPropTypes_IST_AbstractPropEventsHandler_"></a> AddEventsHandler\(string, IST\_AbstractPropEventsHandler\)

```csharp
void AddEventsHandler(string Name, IST_AbstractPropEventsHandler Handler)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [IST\_AbstractPropEventsHandler](STXMLPropTypes.IST\_AbstractPropEventsHandler.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_Assign_STXMLPropTypes_IST_XMLPropPointer_"></a> Assign\(IST\_XMLPropPointer\)

```csharp
void Assign(IST_XMLPropPointer Src)
```

#### Parameters

`Src` [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_AssignHandlers_STXMLPropTypes_IST_XMLPropPointer_"></a> AssignHandlers\(IST\_XMLPropPointer\)

```csharp
void AssignHandlers(IST_XMLPropPointer Src)
```

#### Parameters

`Src` [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_BeginUpdate"></a> BeginUpdate\(\)

```csharp
void BeginUpdate()
```

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ClearHandlersList"></a> ClearHandlersList\(\)

```csharp
void ClearHandlersList()
```

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_DeleteEventsHandler_System_String_"></a> DeleteEventsHandler\(string\)

```csharp
void DeleteEventsHandler(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_EndUpdate"></a> EndUpdate\(\)

```csharp
void EndUpdate()
```

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_FindProperty_System_String_"></a> FindProperty\(string\)

```csharp
IST_XMLPropPointer FindProperty(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_FindPropertyInWholeScope_System_String_"></a> FindPropertyInWholeScope\(string\)

```csharp
IST_XMLPropPointer FindPropertyInWholeScope(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ForceCreateChildPropOfName_System_String_"></a> ForceCreateChildPropOfName\(string\)

```csharp
IST_XMLPropPointer ForceCreateChildPropOfName(string PropName)
```

#### Parameters

`PropName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_GetAttributeAsBoolean_System_String_System_Boolean_"></a> GetAttributeAsBoolean\(string, bool\)

```csharp
bool GetAttributeAsBoolean(string Name, bool DefValue)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DefValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_GetCopy"></a> GetCopy\(\)

```csharp
IST_XMLPropPointer GetCopy()
```

#### Returns

 [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_GetEventsHandler_System_String_"></a> GetEventsHandler\(string\)

```csharp
nint GetEventsHandler(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_GetExpressionValueAsBoolean_System_String_System_Boolean_"></a> GetExpressionValueAsBoolean\(string, bool\)

```csharp
bool GetExpressionValueAsBoolean(string Expr, bool DefValue)
```

#### Parameters

`Expr` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DefValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_GetExpressionValueAsFloat_System_String_System_Double_"></a> GetExpressionValueAsFloat\(string, double\)

```csharp
double GetExpressionValueAsFloat(string Expr, double DefValue)
```

#### Parameters

`Expr` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DefValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_GetExpressionValueAsString_System_String_System_String_"></a> GetExpressionValueAsString\(string, string\)

```csharp
string GetExpressionValueAsString(string Expr, string DefValue)
```

#### Parameters

`Expr` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DefValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_GetFullName_System_Boolean_"></a> GetFullName\(bool\)

```csharp
string GetFullName(bool RootNodeToo)
```

#### Parameters

`RootNodeToo` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_HasArray_System_String_"></a> HasArray\(string\)

```csharp
bool HasArray(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IndexOfPossibleChild_System_String_"></a> IndexOfPossibleChild\(string\)

```csharp
int IndexOfPossibleChild(string TypeName)
```

#### Parameters

`TypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IsArray"></a> IsArray\(\)

```csharp
bool IsArray()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IsAttributesSameWithDefaultValue"></a> IsAttributesSameWithDefaultValue\(\)

```csharp
bool IsAttributesSameWithDefaultValue()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IsCaseNode"></a> IsCaseNode\(\)

```csharp
bool IsCaseNode()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IsEq_STXMLPropTypes_IST_XMLPropPointer_System_Double_System_Double_"></a> IsEq\(IST\_XMLPropPointer, double, double\)

```csharp
bool IsEq(IST_XMLPropPointer p, double LinearTol, double FloatTol)
```

#### Parameters

`p` [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

`LinearTol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`FloatTol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IsInheritFrom_System_String_"></a> IsInheritFrom\(string\)

```csharp
bool IsInheritFrom(string TypeName)
```

#### Parameters

`TypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_IsSameWithDefaultValue"></a> IsSameWithDefaultValue\(\)

```csharp
bool IsSameWithDefaultValue()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_LoadFromDisplacedXMLFile_System_String_System_String_System_String_"></a> LoadFromDisplacedXMLFile\(string, string, string\)

```csharp
void LoadFromDisplacedXMLFile(string AFileName, string OriginalFolder, string OriginalType)
```

#### Parameters

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OriginalFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OriginalType` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_LoadFromExistingXMLFile_System_String_System_String_"></a> LoadFromExistingXMLFile\(string, string\)

```csharp
void LoadFromExistingXMLFile(string AFileName, string AnXMLNodePath)
```

#### Parameters

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AnXMLNodePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_LoadFromSingleFileStream_STXMLPropTypes_IStream_"></a> LoadFromSingleFileStream\(IStream\)

```csharp
void LoadFromSingleFileStream(IStream Stream)
```

#### Parameters

`Stream` [IStream](STXMLPropTypes.IStream.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_LoadFromStream_STXMLPropTypes_IStream_System_Boolean_"></a> LoadFromStream\(IStream, bool\)

```csharp
void LoadFromStream(IStream Stream, bool Compress)
```

#### Parameters

`Stream` [IStream](STXMLPropTypes.IStream.md)

`Compress` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_LoadFromXMLFile_System_String_"></a> LoadFromXMLFile\(string\)

```csharp
void LoadFromXMLFile(string AFileName)
```

#### Parameters

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_LoadFromXMLText_System_String_"></a> LoadFromXMLText\(string\)

```csharp
bool LoadFromXMLText(string XMLText)
```

#### Parameters

`XMLText` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_ResetPossible"></a> ResetPossible\(\)

```csharp
void ResetPossible()
```

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_RestoreDefaultValue"></a> RestoreDefaultValue\(\)

```csharp
void RestoreDefaultValue()
```

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_SaveMarkedToXMLFile_System_String_"></a> SaveMarkedToXMLFile\(string\)

```csharp
void SaveMarkedToXMLFile(string AFileName)
```

#### Parameters

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_SaveToDisplacedXMLFile_System_String_System_String_"></a> SaveToDisplacedXMLFile\(string, string\)

```csharp
void SaveToDisplacedXMLFile(string AFileName, string OriginalFolder)
```

#### Parameters

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OriginalFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_SaveToExistingXMLFile_System_String_System_String_"></a> SaveToExistingXMLFile\(string, string\)

```csharp
void SaveToExistingXMLFile(string AFileName, string AnXMLNodePath)
```

#### Parameters

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AnXMLNodePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_SaveToSingleFileStream_STXMLPropTypes_IStream_"></a> SaveToSingleFileStream\(IStream\)

```csharp
void SaveToSingleFileStream(IStream Stream)
```

#### Parameters

`Stream` [IStream](STXMLPropTypes.IStream.md)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_SaveToStream_STXMLPropTypes_IStream_System_Boolean_"></a> SaveToStream\(IStream, bool\)

```csharp
void SaveToStream(IStream Stream, bool Compress)
```

#### Parameters

`Stream` [IStream](STXMLPropTypes.IStream.md)

`Compress` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_SaveToXMLFile_System_String_"></a> SaveToXMLFile\(string\)

```csharp
void SaveToXMLFile(string AFileName)
```

#### Parameters

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropCaseNode_SaveToXMLText"></a> SaveToXMLText\(\)

```csharp
string SaveToXMLText()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

