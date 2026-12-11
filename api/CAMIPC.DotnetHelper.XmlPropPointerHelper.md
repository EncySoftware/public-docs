# <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper"></a> Class XmlPropPointerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

```csharp
public static class XmlPropPointerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[XmlPropPointerHelper](CAMIPC.DotnetHelper.XmlPropPointerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Arr_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_"></a> Arr\(ComWrapper<ICamIpcXmlPropPointer\>, string\)

Child property of array type. Throws if the property does not exist.

```csharp
public static ComWrapper<ICamIpcXmlPropArray> Arr(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Arr_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Boolean_"></a> Arr\(ComWrapper<ICamIpcXmlPropPointer\>, string, bool\)

Child property of array type. With ignoreMissing a missing property gives IsNull instead of an exception.

```csharp
public static ComWrapper<ICamIpcXmlPropArray> Arr(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Bol_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_"></a> Bol\(ComWrapper<ICamIpcXmlPropPointer\>, string\)

Property value as boolean. Throws if the property does not exist.

```csharp
public static bool Bol(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Bol_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Boolean_"></a> Bol\(ComWrapper<ICamIpcXmlPropPointer\>, string, bool\)

Property value as boolean. With ignoreMissing a missing property gives false instead of an exception.

```csharp
public static bool Bol(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_CStr_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_"></a> CStr\(ComWrapper<ICamIpcXmlPropPointer\>, string\)

Calculated string value of the property. Throws if the property does not exist.

```csharp
public static string CStr(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_CStr_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Boolean_"></a> CStr\(ComWrapper<ICamIpcXmlPropPointer\>, string, bool\)

Calculated string value of the property. With ignoreMissing a missing property gives an empty string instead of an exception.

```csharp
public static string CStr(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> Caption\(ComWrapper<ICamIpcXmlPropPointer\>\)

Property caption as shown in CAM.

```csharp
public static string Caption(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Child_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> Child\(ComWrapper<ICamIpcXmlPropPointer\>\)

First child property, IsNull if there are none. Walk the children with Sibling.

```csharp
public static ComWrapper<ICamIpcXmlPropPointer> Child(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Children_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> Children\(ComWrapper<ICamIpcXmlPropPointer\>\)

Direct children of the property. Every item has to be disposed by the caller.

```csharp
public static List<ComWrapper<ICamIpcXmlPropPointer>> Children(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>\>

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_DefaultValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> DefaultValue\(ComWrapper<ICamIpcXmlPropPointer\>\)

Default property value as text.

```csharp
public static string DefaultValue(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Flt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_"></a> Flt\(ComWrapper<ICamIpcXmlPropPointer\>, string\)

Property value as float. Throws if the property does not exist.

```csharp
public static double Flt(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Flt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Boolean_"></a> Flt\(ComWrapper<ICamIpcXmlPropPointer\>, string, bool\)

Property value as float. With ignoreMissing a missing property gives 0 instead of an exception.

```csharp
public static double Flt(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_InstanceId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> InstanceId\(ComWrapper<ICamIpcXmlPropPointer\>\)

Unique identifier of the instance, as used in IPC messages.

```csharp
public static string InstanceId(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Int_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_"></a> Int\(ComWrapper<ICamIpcXmlPropPointer\>, string\)

Property value as integer. Throws if the property does not exist.

```csharp
public static int Int(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Int_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Boolean_"></a> Int\(ComWrapper<ICamIpcXmlPropPointer\>, string, bool\)

Property value as integer. With ignoreMissing a missing property gives 0 instead of an exception.

```csharp
public static int Int(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> Name\(ComWrapper<ICamIpcXmlPropPointer\>\)

Property name, the one to pass to Flt, Str and the other getters of the parent.

```csharp
public static string Name(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_ParamType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> ParamType\(ComWrapper<ICamIpcXmlPropPointer\>\)

Property type name.

```csharp
public static string ParamType(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Parent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> Parent\(ComWrapper<ICamIpcXmlPropPointer\>\)

Parent property, IsNull for the root.

```csharp
public static ComWrapper<ICamIpcXmlPropPointer> Parent(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_PropExists_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_"></a> PropExists\(ComWrapper<ICamIpcXmlPropPointer\>, string\)

Whether the property exists. Checks a key without the error the typed getters throw for a missing one.

```csharp
public static bool PropExists(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Ptr_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_"></a> Ptr\(ComWrapper<ICamIpcXmlPropPointer\>, string\)

Property value as a pointer to another XML property. Throws if the property does not exist.

```csharp
public static ComWrapper<ICamIpcXmlPropPointer> Ptr(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Ptr_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Boolean_"></a> Ptr\(ComWrapper<ICamIpcXmlPropPointer\>, string, bool\)

Property value as a pointer to another XML property. With ignoreMissing a missing property gives IsNull instead of an exception.

```csharp
public static ComWrapper<ICamIpcXmlPropPointer> Ptr(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_SetBol_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Boolean_"></a> SetBol\(ComWrapper<ICamIpcXmlPropPointer\>, string, bool\)

Set the property value as boolean. Throws if the property does not exist.

```csharp
public static void SetBol(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, bool value)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_SetBol_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Boolean_System_Boolean_"></a> SetBol\(ComWrapper<ICamIpcXmlPropPointer\>, string, bool, bool\)

Set the property value as boolean. With ignoreMissing a missing property is skipped instead of an exception.

```csharp
public static void SetBol(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, bool value, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_SetFlt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Double_"></a> SetFlt\(ComWrapper<ICamIpcXmlPropPointer\>, string, double\)

Set the property value as float. Throws if the property does not exist.

```csharp
public static void SetFlt(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, double value)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_SetFlt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Double_System_Boolean_"></a> SetFlt\(ComWrapper<ICamIpcXmlPropPointer\>, string, double, bool\)

Set the property value as float. With ignoreMissing a missing property is skipped instead of an exception.

```csharp
public static void SetFlt(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, double value, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_SetInt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Int32_"></a> SetInt\(ComWrapper<ICamIpcXmlPropPointer\>, string, int\)

Set the property value as integer. Throws if the property does not exist.

```csharp
public static void SetInt(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, int value)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_SetInt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Int32_System_Boolean_"></a> SetInt\(ComWrapper<ICamIpcXmlPropPointer\>, string, int, bool\)

Set the property value as integer. With ignoreMissing a missing property is skipped instead of an exception.

```csharp
public static void SetInt(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, int value, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_SetStr_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_String_"></a> SetStr\(ComWrapper<ICamIpcXmlPropPointer\>, string, string\)

Set the property value as string. Throws if the property does not exist.

```csharp
public static void SetStr(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, string value)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_SetStr_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_String_System_Boolean_"></a> SetStr\(ComWrapper<ICamIpcXmlPropPointer\>, string, string, bool\)

Set the property value as string. With ignoreMissing a missing property is skipped instead of an exception.

```csharp
public static void SetStr(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, string value, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Sibling_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> Sibling\(ComWrapper<ICamIpcXmlPropPointer\>\)

Next property on the same level, IsNull for the last one.

```csharp
public static ComWrapper<ICamIpcXmlPropPointer> Sibling(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_SimpleType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> SimpleType\(ComWrapper<ICamIpcXmlPropPointer\>\)

Simple property type: which getter reads it, or whether it is a group or an array.

```csharp
public static TSTSimplePropType SimpleType(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [TSTSimplePropType](STXMLPropTypes.TSTSimplePropType.md)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Str_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_"></a> Str\(ComWrapper<ICamIpcXmlPropPointer\>, string\)

Property value as string. Throws if the property does not exist.

```csharp
public static string Str(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_XmlPropPointerHelper_Str_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_String_System_Boolean_"></a> Str\(ComWrapper<ICamIpcXmlPropPointer\>, string, bool\)

Property value as string. With ignoreMissing a missing property gives an empty string instead of an exception.

```csharp
public static string Str(this ComWrapper<ICamIpcXmlPropPointer> xmlPropCom, string name, bool ignoreMissing)
```

#### Parameters

`xmlPropCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ignoreMissing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

