# <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper"></a> Class XMLPropPointerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

```csharp
public static class XMLPropPointerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[XMLPropPointerHelper](CAMAPI.DotnetHelper.XMLPropPointerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_AddEventsHandler_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_STXMLPropTypes_IST_AbstractPropEventsHandler_"></a> AddEventsHandler\(ComWrapper<IST\_XMLPropPointer\>, string, IST\_AbstractPropEventsHandler\)

Subscribe to XML property event tracking

```csharp
public static void AddEventsHandler(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, IST_AbstractPropEventsHandler Handler)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [IST\_AbstractPropEventsHandler](STXMLPropTypes.IST_AbstractPropEventsHandler.md)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Arr_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> Arr\(ComWrapper<IST\_XMLPropPointer\>, string\)

Retrieves the array property by name. Throws if the property does not exist

```csharp
public static ComWrapper<IST_XMLPropArray> Arr(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropArray](STXMLPropTypes.IST_XMLPropArray.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Arr_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> Arr\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Retrieves the array property by name. With ignoreMissing a missing property gives IsNull instead of an exception

```csharp
public static ComWrapper<IST_XMLPropArray> Arr(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropArray](STXMLPropTypes.IST_XMLPropArray.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Assign_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__STXMLPropTypes_IST_XMLPropPointer_"></a> Assign\(ComWrapper<IST\_XMLPropPointer\>, IST\_XMLPropPointer\)

Copy data from another property

```csharp
public static void Assign(this ComWrapper<IST_XMLPropPointer> XMLPropCom, IST_XMLPropPointer Src)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`Src` [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_AssignHandlers_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__STXMLPropTypes_IST_XMLPropPointer_"></a> AssignHandlers\(ComWrapper<IST\_XMLPropPointer\>, IST\_XMLPropPointer\)

Copy event handlers from another similar property

```csharp
public static void AssignHandlers(this ComWrapper<IST_XMLPropPointer> XMLPropCom, IST_XMLPropPointer Src)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`Src` [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Attribute_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> Attribute\(ComWrapper<IST\_XMLPropPointer\>, string\)

Gets the attribute value by name

```csharp
public static string Attribute(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_AttributeBol_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> AttributeBol\(ComWrapper<IST\_XMLPropPointer\>, string\)

Checks if the attribute is a boolean

```csharp
public static bool AttributeBol(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_AttributeExists_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> AttributeExists\(ComWrapper<IST\_XMLPropPointer\>, string\)

Checks if the attribute exists by name

```csharp
public static bool AttributeExists(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_AttributeFlt_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> AttributeFlt\(ComWrapper<IST\_XMLPropPointer\>, string\)

Gets the float attribute value by name

```csharp
public static double AttributeFlt(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_AttributeInt_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> AttributeInt\(ComWrapper<IST\_XMLPropPointer\>, string\)

Gets the integer attribute value by name

```csharp
public static int AttributeInt(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_AttributeList_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> AttributeList\(ComWrapper<IST\_XMLPropPointer\>\)

Attributes list

```csharp
public static ComWrapper<IST_XMLPropAttributesList> AttributeList(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropAttributesList](STXMLPropTypes.IST_XMLPropAttributesList.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_BeginUpdate_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> BeginUpdate\(ComWrapper<IST\_XMLPropPointer\>\)

Begins updating the property

```csharp
public static void BeginUpdate(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Bol_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> Bol\(ComWrapper<IST\_XMLPropPointer\>, string\)

Checks if the boolean property by name is true. Throws if the property does not exist

```csharp
public static bool Bol(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Bol_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> Bol\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Checks if the boolean property by name is true. With ignoreMissing a missing property gives false instead of an exception

```csharp
public static bool Bol(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_CStr_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> CStr\(ComWrapper<IST\_XMLPropPointer\>, string\)

Gets the calculated string property value by name. Throws if the property does not exist

```csharp
public static string CStr(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_CStr_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> CStr\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Gets the calculated string property value by name. With ignoreMissing a missing property gives an empty string instead of an exception

```csharp
public static string CStr(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> Caption\(ComWrapper<IST\_XMLPropPointer\>\)

Property caption

```csharp
public static string Caption(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Child_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> Child\(ComWrapper<IST\_XMLPropPointer\>\)

Child property

```csharp
public static ComWrapper<IST_XMLPropPointer> Child(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_ClearHandlersList_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> ClearHandlersList\(ComWrapper<IST\_XMLPropPointer\>\)

Clears the list of event handlers

```csharp
public static void ClearHandlersList(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_DataText_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> DataText\(ComWrapper<IST\_XMLPropPointer\>\)

XML representation of the property

```csharp
public static string DataText(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_DefaultValue_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> DefaultValue\(ComWrapper<IST\_XMLPropPointer\>\)

Default property value

```csharp
public static string DefaultValue(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_DeleteEventsHandler_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> DeleteEventsHandler\(ComWrapper<IST\_XMLPropPointer\>, string\)

Deletes an event handler by name

```csharp
public static void DeleteEventsHandler(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Descriptor_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> Descriptor\(ComWrapper<IST\_XMLPropPointer\>\)

Property descriptor

```csharp
public static ComWrapper<IST_XMLPropDescriptor> Descriptor(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropDescriptor](STXMLPropTypes.IST_XMLPropDescriptor.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_EndUpdate_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> EndUpdate\(ComWrapper<IST\_XMLPropPointer\>\)

Ends updating the property

```csharp
public static void EndUpdate(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_EnumerateChildren_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> EnumerateChildren\(ComWrapper<IST\_XMLPropPointer\>\)

Enumerates the direct child properties (Child then Sibling chain).
The enumerator owns and disposes each yielded wrapper — do not wrap the loop variable in <code>using</code>.

```csharp
public static IEnumerable<ComWrapper<IST_XMLPropPointer>> EnumerateChildren(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_FindProperty_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> FindProperty\(ComWrapper<IST\_XMLPropPointer\>, string\)

Find property by Name

```csharp
public static ComWrapper<IST_XMLPropPointer> FindProperty(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_FindPropertyInWholeScope_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> FindPropertyInWholeScope\(ComWrapper<IST\_XMLPropPointer\>, string\)

Find property in whole scope

```csharp
public static ComWrapper<IST_XMLPropPointer> FindPropertyInWholeScope(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Flt_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> Flt\(ComWrapper<IST\_XMLPropPointer\>, string\)

Gets the float property value by name. Throws if the property does not exist

```csharp
public static double Flt(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Flt_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> Flt\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Gets the float property value by name. With ignoreMissing a missing property gives 0 instead of an exception

```csharp
public static double Flt(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_ForceCreateChildPropOfName_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> ForceCreateChildPropOfName\(ComWrapper<IST\_XMLPropPointer\>, string\)

Find property by Name

```csharp
public static ComWrapper<IST_XMLPropPointer> ForceCreateChildPropOfName(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string propName)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`propName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_GetAttributeAsBoolean_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> GetAttributeAsBoolean\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Gets the boolean attribute value by name with a default value

```csharp
public static bool GetAttributeAsBoolean(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool DefValue)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DefValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_GetCopy_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> GetCopy\(ComWrapper<IST\_XMLPropPointer\>\)

Create a copy along with child elements

```csharp
public static ComWrapper<IST_XMLPropPointer> GetCopy(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_GetEventsHandler_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> GetEventsHandler\(ComWrapper<IST\_XMLPropPointer\>, string\)

Get events handler

```csharp
public static nint GetEventsHandler(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_GetExpressionValueAsBoolean_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> GetExpressionValueAsBoolean\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Gets the boolean expression value as boolean

```csharp
public static bool GetExpressionValueAsBoolean(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string Expr, bool DefValue)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`Expr` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DefValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_GetExpressionValueAsFloat_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Double_"></a> GetExpressionValueAsFloat\(ComWrapper<IST\_XMLPropPointer\>, string, double\)

Gets the float expression value as float

```csharp
public static double GetExpressionValueAsFloat(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string Expr, double DefValue)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`Expr` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DefValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_GetExpressionValueAsString_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_String_"></a> GetExpressionValueAsString\(ComWrapper<IST\_XMLPropPointer\>, string, string\)

Gets the string expression value as string

```csharp
public static string GetExpressionValueAsString(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string Expr, string DefValue)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`Expr` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DefValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_GetFullName_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_Boolean_"></a> GetFullName\(ComWrapper<IST\_XMLPropPointer\>, bool\)

Gets the full name of the property

```csharp
public static string GetFullName(this ComWrapper<IST_XMLPropPointer> XMLPropCom, bool RootNodeToo)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`RootNodeToo` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_HasArray_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> HasArray\(ComWrapper<IST\_XMLPropPointer\>, string\)

Return true, if the property has a child array (IST_PropArray) named Name

```csharp
public static bool HasArray(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Int_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> Int\(ComWrapper<IST\_XMLPropPointer\>, string\)

Gets the integer property value by name. Throws if the property does not exist

```csharp
public static int Int(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Int_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> Int\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Gets the integer property value by name. With ignoreMissing a missing property gives 0 instead of an exception

```csharp
public static int Int(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_IsArray_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> IsArray\(ComWrapper<IST\_XMLPropPointer\>\)

Return true, if the property is an array (IST_PropArray)

```csharp
public static bool IsArray(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_IsAttributesSameWithDefaultValue_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> IsAttributesSameWithDefaultValue\(ComWrapper<IST\_XMLPropPointer\>\)

Restore the default attributes

```csharp
public static bool IsAttributesSameWithDefaultValue(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_IsCaseNode_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> IsCaseNode\(ComWrapper<IST\_XMLPropPointer\>\)

Return true, if the property is a switchable complex type (IST_XMLPropCaseNode)

```csharp
public static bool IsCaseNode(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_IsComputed_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> IsComputed\(ComWrapper<IST\_XMLPropPointer\>\)

Is computed property

```csharp
public static bool IsComputed(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_IsEnabled_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> IsEnabled\(ComWrapper<IST\_XMLPropPointer\>\)

Enabled state of the property

```csharp
public static bool IsEnabled(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_IsEq_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__STXMLPropTypes_IST_XMLPropPointer_System_Double_System_Double_"></a> IsEq\(ComWrapper<IST\_XMLPropPointer\>, IST\_XMLPropPointer, double, double\)

Restore the default attributes

```csharp
public static bool IsEq(this ComWrapper<IST_XMLPropPointer> XMLPropCom, IST_XMLPropPointer p, double LinearTol, double FloatTol)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`p` [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

`LinearTol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`FloatTol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_IsInheritFrom_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> IsInheritFrom\(ComWrapper<IST\_XMLPropPointer\>, string\)

Is property type a descendant of type TypeName

```csharp
public static bool IsInheritFrom(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string typename)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`typename` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_IsObsolete_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> IsObsolete\(ComWrapper<IST\_XMLPropPointer\>\)

Return True, if the property is obsolete and shouldn't be used in new versions

```csharp
public static bool IsObsolete(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_IsReadOnly_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> IsReadOnly\(ComWrapper<IST\_XMLPropPointer\>\)

Is the property read-only

```csharp
public static bool IsReadOnly(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_IsSameWithDefaultValue_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> IsSameWithDefaultValue\(ComWrapper<IST\_XMLPropPointer\>\)

Return true, if the property is a switchable complex type (IST_XMLPropCaseNode)

```csharp
public static bool IsSameWithDefaultValue(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_LoadFromDisplacedXMLFile_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_String_System_String_"></a> LoadFromDisplacedXMLFile\(ComWrapper<IST\_XMLPropPointer\>, string, string, string\)

Load from displaced XML file

```csharp
public static void LoadFromDisplacedXMLFile(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string AFileName, string OriginalFolder, string OriginalType)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OriginalFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OriginalType` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_LoadFromExistingXMLFile_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_String_"></a> LoadFromExistingXMLFile\(ComWrapper<IST\_XMLPropPointer\>, string, string\)

Load from existing XML file

```csharp
public static void LoadFromExistingXMLFile(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string AFileName, string AnXMLNodePath)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AnXMLNodePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_LoadFromSingleFileStream_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__STXMLPropTypes_IStream_"></a> LoadFromSingleFileStream\(ComWrapper<IST\_XMLPropPointer\>, IStream\)

Load from single file stream

```csharp
public static void LoadFromSingleFileStream(this ComWrapper<IST_XMLPropPointer> XMLPropCom, IStream Stream)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`Stream` [IStream](STXMLPropTypes.IStream.md)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_LoadFromStream_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__STXMLPropTypes_IStream_System_Boolean_"></a> LoadFromStream\(ComWrapper<IST\_XMLPropPointer\>, IStream, bool\)

Loads the property from a stream

```csharp
public static void LoadFromStream(this ComWrapper<IST_XMLPropPointer> XMLPropCom, IStream Stream, bool Compress)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`Stream` [IStream](STXMLPropTypes.IStream.md)

`Compress` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_LoadFromXMLFile_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> LoadFromXMLFile\(ComWrapper<IST\_XMLPropPointer\>, string\)

Load from XML file

```csharp
public static void LoadFromXMLFile(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string AFileName)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_LoadFromXMLText_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> LoadFromXMLText\(ComWrapper<IST\_XMLPropPointer\>, string\)

Load content of properites from the specified XML text string.

```csharp
public static bool LoadFromXMLText(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string XMLText)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`XMLText` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Name_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> Name\(ComWrapper<IST\_XMLPropPointer\>\)

Property name

```csharp
public static string Name(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_NodeValue_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> NodeValue\(ComWrapper<IST\_XMLPropPointer\>\)

Property value as text

```csharp
public static string NodeValue(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_ParamType_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> ParamType\(ComWrapper<IST\_XMLPropPointer\>\)

Property type

```csharp
public static string ParamType(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Parent_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> Parent\(ComWrapper<IST\_XMLPropPointer\>\)

Parent property

```csharp
public static ComWrapper<IST_XMLPropPointer> Parent(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_PropEnabled_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> PropEnabled\(ComWrapper<IST\_XMLPropPointer\>, string\)

Checks if the property is enabled by name

```csharp
public static bool PropEnabled(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_PropExists_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> PropExists\(ComWrapper<IST\_XMLPropPointer\>, string\)

Checks if the property exists

```csharp
public static bool PropExists(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Ptr_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> Ptr\(ComWrapper<IST\_XMLPropPointer\>, string\)

Gets the pointer property. Throws if the property does not exist

```csharp
public static ComWrapper<IST_XMLPropPointer> Ptr(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Ptr_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> Ptr\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Gets the pointer property. With ignoreMissing a missing property gives IsNull instead of an exception

```csharp
public static ComWrapper<IST_XMLPropPointer> Ptr(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_RawAttribute_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> RawAttribute\(ComWrapper<IST\_XMLPropPointer\>, string\)

Gets the raw attribute value by name.

```csharp
public static string RawAttribute(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_RestoreDefaultValue_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> RestoreDefaultValue\(ComWrapper<IST\_XMLPropPointer\>\)

Restore the default value

```csharp
public static void RestoreDefaultValue(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SaveMarkedToXMLFile_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> SaveMarkedToXMLFile\(ComWrapper<IST\_XMLPropPointer\>, string\)

Save marked to XML file

```csharp
public static void SaveMarkedToXMLFile(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string AFileName)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SaveToDisplacedXMLFile_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_String_"></a> SaveToDisplacedXMLFile\(ComWrapper<IST\_XMLPropPointer\>, string, string\)

Save to displaced XML file

```csharp
public static void SaveToDisplacedXMLFile(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string AFileName, string OriginalFolder)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OriginalFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SaveToExistingXMLFile_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_String_"></a> SaveToExistingXMLFile\(ComWrapper<IST\_XMLPropPointer\>, string, string\)

Save to existing XML file

```csharp
public static void SaveToExistingXMLFile(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string AFileName, string AnXMLNodePath)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AnXMLNodePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SaveToFileMark_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> SaveToFileMark\(ComWrapper<IST\_XMLPropPointer\>\)

Get save to file mark

```csharp
public static bool SaveToFileMark(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SaveToSingleFileStream_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__STXMLPropTypes_IStream_"></a> SaveToSingleFileStream\(ComWrapper<IST\_XMLPropPointer\>, IStream\)

Save to single file stream

```csharp
public static void SaveToSingleFileStream(this ComWrapper<IST_XMLPropPointer> XMLPropCom, IStream Stream)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`Stream` [IStream](STXMLPropTypes.IStream.md)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SaveToStream_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__STXMLPropTypes_IStream_System_Boolean_"></a> SaveToStream\(ComWrapper<IST\_XMLPropPointer\>, IStream, bool\)

```csharp
public static void SaveToStream(this ComWrapper<IST_XMLPropPointer> XMLPropCom, IStream Stream, bool Compress)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`Stream` [IStream](STXMLPropTypes.IStream.md)

`Compress` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SaveToXMLFile_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> SaveToXMLFile\(ComWrapper<IST\_XMLPropPointer\>, string\)

Save to XML file

```csharp
public static void SaveToXMLFile(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string AFileName)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`AFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SaveToXMLText_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> SaveToXMLText\(ComWrapper<IST\_XMLPropPointer\>\)

Save content of properites to an XML text string.

```csharp
public static string SaveToXMLText(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetAttribute_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_String_"></a> SetAttribute\(ComWrapper<IST\_XMLPropPointer\>, string, string\)

Sets the attribute value by name

```csharp
public static void SetAttribute(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, string value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetAttributeBol_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> SetAttributeBol\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Sets the boolean attribute value by name

```csharp
public static void SetAttributeBol(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetAttributeFlt_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Double_"></a> SetAttributeFlt\(ComWrapper<IST\_XMLPropPointer\>, string, double\)

Sets the float attribute value by name

```csharp
public static void SetAttributeFlt(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, double value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetAttributeInt_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Int32_"></a> SetAttributeInt\(ComWrapper<IST\_XMLPropPointer\>, string, int\)

Sets the integer attribute value by name

```csharp
public static void SetAttributeInt(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, int value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetBol_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> SetBol\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Sets the boolean property value by name. Throws if the property does not exist

```csharp
public static void SetBol(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetBol_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_System_Boolean_"></a> SetBol\(ComWrapper<IST\_XMLPropPointer\>, string, bool, bool\)

Sets the boolean property value by name. With ignoreMissing a missing property is skipped instead of an exception

```csharp
public static void SetBol(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool value, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetFlt_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Double_"></a> SetFlt\(ComWrapper<IST\_XMLPropPointer\>, string, double\)

Sets the float property value by name. Throws if the property does not exist

```csharp
public static void SetFlt(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, double value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetFlt_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Double_System_Boolean_"></a> SetFlt\(ComWrapper<IST\_XMLPropPointer\>, string, double, bool\)

Sets the float property value by name. With ignoreMissing a missing property is skipped instead of an exception

```csharp
public static void SetFlt(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, double value, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetInt_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Int32_"></a> SetInt\(ComWrapper<IST\_XMLPropPointer\>, string, int\)

Sets the integer property value by name. Throws if the property does not exist

```csharp
public static void SetInt(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, int value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetInt_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Int32_System_Boolean_"></a> SetInt\(ComWrapper<IST\_XMLPropPointer\>, string, int, bool\)

Sets the integer property value by name. With ignoreMissing a missing property is skipped instead of an exception

```csharp
public static void SetInt(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, int value, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetNodeValue_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> SetNodeValue\(ComWrapper<IST\_XMLPropPointer\>, string\)

Set property value as text

```csharp
public static void SetNodeValue(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetPropEnabled_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> SetPropEnabled\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Sets the enabled state of the property by name

```csharp
public static void SetPropEnabled(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetRawAttribute_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_String_"></a> SetRawAttribute\(ComWrapper<IST\_XMLPropPointer\>, string, string\)

Sets the raw attribute value by name

```csharp
public static void SetRawAttribute(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, string value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetSaveToFileMark_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_Boolean_"></a> SetSaveToFileMark\(ComWrapper<IST\_XMLPropPointer\>, bool\)

Set save to file mark

```csharp
public static void SetSaveToFileMark(this ComWrapper<IST_XMLPropPointer> XMLPropCom, bool value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetStr_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_String_"></a> SetStr\(ComWrapper<IST\_XMLPropPointer\>, string, string\)

Sets the string property value by name. Throws if the property does not exist

```csharp
public static void SetStr(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, string value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetStr_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_String_System_Boolean_"></a> SetStr\(ComWrapper<IST\_XMLPropPointer\>, string, string, bool\)

Sets the string property value by name. With ignoreMissing a missing property is skipped instead of an exception

```csharp
public static void SetStr(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, string value, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetUpdated_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_Boolean_"></a> SetUpdated\(ComWrapper<IST\_XMLPropPointer\>, bool\)

Return True, if the property (or any of its child properties) was updated during Begin-EndUpdate

```csharp
public static void SetUpdated(this ComWrapper<IST_XMLPropPointer> XMLPropCom, bool value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetValueAsBoolean_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_Boolean_"></a> SetValueAsBoolean\(ComWrapper<IST\_XMLPropPointer\>, bool\)

Set the value of the corresponding type

```csharp
public static void SetValueAsBoolean(this ComWrapper<IST_XMLPropPointer> XMLPropCom, bool value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetValueAsDouble_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_Double_"></a> SetValueAsDouble\(ComWrapper<IST\_XMLPropPointer\>, double\)

Set value as double

```csharp
public static void SetValueAsDouble(this ComWrapper<IST_XMLPropPointer> XMLPropCom, double value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetValueAsInteger_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_Int32_"></a> SetValueAsInteger\(ComWrapper<IST\_XMLPropPointer\>, int\)

Set value as integer

```csharp
public static void SetValueAsInteger(this ComWrapper<IST_XMLPropPointer> XMLPropCom, int value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetValueAsString_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> SetValueAsString\(ComWrapper<IST\_XMLPropPointer\>, string\)

Set value as string

```csharp
public static void SetValueAsString(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SetVersion_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_Int32_"></a> SetVersion\(ComWrapper<IST\_XMLPropPointer\>, int\)

XML property version (ReadVer), which may not match the XML type version

```csharp
public static void SetVersion(this ComWrapper<IST_XMLPropPointer> XMLPropCom, int value)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Sibling_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> Sibling\(ComWrapper<IST\_XMLPropPointer\>\)

Sibling property

```csharp
public static ComWrapper<IST_XMLPropPointer> Sibling(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_SimpleType_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> SimpleType\(ComWrapper<IST\_XMLPropPointer\>\)

Simple property type

```csharp
public static TSTSimplePropType SimpleType(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [TSTSimplePropType](STXMLPropTypes.TSTSimplePropType.md)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Str_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_"></a> Str\(ComWrapper<IST\_XMLPropPointer\>, string\)

Gets the string property value by name. Throws if the property does not exist

```csharp
public static string Str(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Str_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__System_String_System_Boolean_"></a> Str\(ComWrapper<IST\_XMLPropPointer\>, string, bool\)

Gets the string property value by name. With ignoreMissing a missing property gives an empty string instead of an exception

```csharp
public static string Str(this ComWrapper<IST_XMLPropPointer> XMLPropCom, string name, bool ignoreMissing)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_UpdateCount_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> UpdateCount\(ComWrapper<IST\_XMLPropPointer\>\)

Number of pending BeginUpdate calls

```csharp
public static int UpdateCount(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_UpdateStamp_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> UpdateStamp\(ComWrapper<IST\_XMLPropPointer\>\)

Gets the update stamp of the property

```csharp
public static ulong UpdateStamp(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Updated_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> Updated\(ComWrapper<IST\_XMLPropPointer\>\)

Return True, if the property (or any of its child properties) was updated during Begin-EndUpdate

```csharp
public static bool Updated(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_ValueAsBoolean_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> ValueAsBoolean\(ComWrapper<IST\_XMLPropPointer\>\)

Get the value of the corresponding type

```csharp
public static bool ValueAsBoolean(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_ValueAsCalculatedString_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> ValueAsCalculatedString\(ComWrapper<IST\_XMLPropPointer\>\)

Get value as calculated string

```csharp
public static string ValueAsCalculatedString(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_ValueAsDouble_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> ValueAsDouble\(ComWrapper<IST\_XMLPropPointer\>\)

Get value as double

```csharp
public static double ValueAsDouble(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_ValueAsInteger_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> ValueAsInteger\(ComWrapper<IST\_XMLPropPointer\>\)

Get value as integer

```csharp
public static int ValueAsInteger(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_ValueAsString_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> ValueAsString\(ComWrapper<IST\_XMLPropPointer\>\)

Get value as string

```csharp
public static string ValueAsString(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropPointerHelper_Version_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> Version\(ComWrapper<IST\_XMLPropPointer\>\)

XML property version (ReadVer), which may not match the XML type version

```csharp
public static int Version(this ComWrapper<IST_XMLPropPointer> XMLPropCom)
```

#### Parameters

`XMLPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

