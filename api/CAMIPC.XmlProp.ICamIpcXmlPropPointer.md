# <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer"></a> Interface ICamIpcXmlPropPointer

Namespace: [CAMIPC.XmlProp](CAMIPC.XmlProp.md)  
Assembly: CAMIPC.XmlProp.dll  

```csharp
[Guid("5A14E9DB-4A95-473D-8B94-1F4765684718")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcXmlPropPointer
```

## Properties

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Arr_System_String_"></a> Arr\[string\]

```csharp
ICamIpcXmlPropArray Arr[string Name] { get; }
```

#### Property Value

 [ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Bol_System_String_"></a> Bol\[string\]

```csharp
bool Bol[string Name] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_CStr_System_String_"></a> CStr\[string\]

```csharp
string CStr[string Name] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Caption"></a> Caption

```csharp
string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Child"></a> Child

```csharp
ICamIpcXmlPropPointer Child { get; }
```

#### Property Value

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_DefaultValue"></a> DefaultValue

```csharp
string DefaultValue { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Flt_System_String_"></a> Flt\[string\]

```csharp
double Flt[string Name] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Int_System_String_"></a> Int\[string\]

```csharp
int Int[string Name] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_ParamType"></a> ParamType

```csharp
string ParamType { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Parent"></a> Parent

```csharp
ICamIpcXmlPropPointer Parent { get; }
```

#### Property Value

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_PropExists_System_String_"></a> PropExists\[string\]

```csharp
bool PropExists[string Name] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Ptr_System_String_"></a> Ptr\[string\]

```csharp
ICamIpcXmlPropPointer Ptr[string Name] { get; }
```

#### Property Value

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Sibling"></a> Sibling

```csharp
ICamIpcXmlPropPointer Sibling { get; }
```

#### Property Value

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_SimpleType"></a> SimpleType

```csharp
TSTSimplePropType SimpleType { get; }
```

#### Property Value

 [TSTSimplePropType](STXMLPropTypes.TSTSimplePropType.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_Str_System_String_"></a> Str\[string\]

```csharp
string Str[string Name] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_GetArray_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetArray\(string, ref TExecuteContext\)

```csharp
ICamIpcXmlPropArray GetArray(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_GetBoolean_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBoolean\(string, ref TExecuteContext\)

```csharp
bool GetBoolean(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_GetCalculatedString_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCalculatedString\(string, ref TExecuteContext\)

```csharp
string GetCalculatedString(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_GetFloat_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFloat\(string, ref TExecuteContext\)

```csharp
double GetFloat(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_GetInteger_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInteger\(string, ref TExecuteContext\)

```csharp
int GetInteger(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_GetPointer_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPointer\(string, ref TExecuteContext\)

```csharp
ICamIpcXmlPropPointer GetPointer(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_GetString_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetString\(string, ref TExecuteContext\)

```csharp
string GetString(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_SetBoolean_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetBoolean\(string, bool, ref TExecuteContext\)

```csharp
void SetBoolean(string Name, bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_SetFloat_System_String_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFloat\(string, double, ref TExecuteContext\)

```csharp
void SetFloat(string Name, double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_SetInteger_System_String_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetInteger\(string, int, ref TExecuteContext\)

```csharp
void SetInteger(string Name, int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_XmlProp_ICamIpcXmlPropPointer_SetString_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetString\(string, string, ref TExecuteContext\)

```csharp
void SetString(string Name, string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

