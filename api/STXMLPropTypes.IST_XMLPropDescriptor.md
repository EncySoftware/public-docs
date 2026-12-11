# <a id="STXMLPropTypes_IST_XMLPropDescriptor"></a> Interface IST\_XMLPropDescriptor

Namespace: [STXMLPropTypes](STXMLPropTypes.md)  
Assembly: STXMLPropTypes.dll  

```csharp
[Guid("48CF9678-1AE5-4A9A-A95B-332D6C44CCED")]
public interface IST_XMLPropDescriptor : IST_RealLanguageItem
```

#### Implements

[IST\_RealLanguageItem](STXMLPropTypes.IST\_RealLanguageItem.md)

## Properties

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_Attribute_System_String_"></a> Attribute\[string\]

```csharp
string Attribute[string Name] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_AttributeBol_System_String_"></a> AttributeBol\[string\]

```csharp
bool AttributeBol[string Name] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_AttributeExists_System_String_"></a> AttributeExists\[string\]

```csharp
bool AttributeExists[string Name] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_AttributeFlt_System_String_"></a> AttributeFlt\[string\]

```csharp
double AttributeFlt[string Name] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_AttributeInt_System_String_"></a> AttributeInt\[string\]

```csharp
int AttributeInt[string Name] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_AttributesList"></a> AttributesList

```csharp
IST_XMLPropAttributesList AttributesList { get; }
```

#### Property Value

 [IST\_XMLPropAttributesList](STXMLPropTypes.IST\_XMLPropAttributesList.md)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_Child"></a> Child

```csharp
IST_XMLPropDescriptor Child { get; }
```

#### Property Value

 [IST\_XMLPropDescriptor](STXMLPropTypes.IST\_XMLPropDescriptor.md)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_CollectionKeyField"></a> CollectionKeyField

```csharp
string CollectionKeyField { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_CollectionValueField"></a> CollectionValueField

```csharp
string CollectionValueField { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_DeclarationFileName"></a> DeclarationFileName

```csharp
string DeclarationFileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_DefaultValue"></a> DefaultValue

```csharp
string DefaultValue { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_Owner"></a> Owner

```csharp
IST_XMLPropDescriptor Owner { get; }
```

#### Property Value

 [IST\_XMLPropDescriptor](STXMLPropTypes.IST\_XMLPropDescriptor.md)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_OwnerNameSpace"></a> OwnerNameSpace

```csharp
IST_NameSpace OwnerNameSpace { get; }
```

#### Property Value

 [IST\_NameSpace](STXMLPropTypes.IST\_NameSpace.md)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_ParamType"></a> ParamType

```csharp
string ParamType { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_ProtoType"></a> ProtoType

```csharp
IST_XMLPropDescriptor ProtoType { get; }
```

#### Property Value

 [IST\_XMLPropDescriptor](STXMLPropTypes.IST\_XMLPropDescriptor.md)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_Sibling"></a> Sibling

```csharp
IST_XMLPropDescriptor Sibling { get; }
```

#### Property Value

 [IST\_XMLPropDescriptor](STXMLPropTypes.IST\_XMLPropDescriptor.md)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_SimpleType"></a> SimpleType

```csharp
TSTSimplePropType SimpleType { get; }
```

#### Property Value

 [TSTSimplePropType](STXMLPropTypes.TSTSimplePropType.md)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_Version"></a> Version

```csharp
int Version { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_GetAttributeAsBoolean_System_String_System_Boolean_"></a> GetAttributeAsBoolean\(string, bool\)

```csharp
bool GetAttributeAsBoolean(string Name, bool DefValue)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DefValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STXMLPropTypes_IST_XMLPropDescriptor_IsInheritFrom_System_String_"></a> IsInheritFrom\(string\)

```csharp
bool IsInheritFrom(string TypeName)
```

#### Parameters

`TypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

