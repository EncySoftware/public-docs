# <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute"></a> Interface ICamApiStringCustomAttribute

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[Guid("FBA40A41-4192-48BA-9385-1F2850003549")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiStringCustomAttribute : ICamApiCustomAttributeWithValue, ICamApiCustomAttribute
```

#### Implements

[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md), 
[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_Description"></a> Description

```csharp
string Description { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_EnumValues"></a> EnumValues

```csharp
ICamApiAttributeStringEnumValues EnumValues { get; }
```

#### Property Value

 [ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_InstanceID"></a> InstanceID

```csharp
Guid InstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_IsUntyped"></a> IsUntyped

```csharp
bool IsUntyped { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_ParentInstanceID"></a> ParentInstanceID

```csharp
Guid ParentInstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_ReadOnly"></a> ReadOnly

```csharp
bool ReadOnly { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_Restrictions"></a> Restrictions

```csharp
TAttributeValueRestriction Restrictions { get; set; }
```

#### Property Value

 [TAttributeValueRestriction](CAMAPI.CustomAttributes.TAttributeValueRestriction.md)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_TypeCategoryID"></a> TypeCategoryID

```csharp
Guid TypeCategoryID { get; set; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_TypeID"></a> TypeID

```csharp
Guid TypeID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_Units"></a> Units

```csharp
string Units { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_Value"></a> Value

```csharp
string Value { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_ValueType"></a> ValueType

```csharp
TCustomAttributeValueType ValueType { get; }
```

#### Property Value

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

### <a id="CAMAPI_CustomAttributes_ICamApiStringCustomAttribute_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

