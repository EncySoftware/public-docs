# <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute"></a> Interface ICamApiIntegerCustomAttribute

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("82D6ECFF-77CF-45BB-9C16-FBF7B1139762")]
public interface ICamApiIntegerCustomAttribute : ICamApiCustomAttributeWithValue, ICamApiCustomAttribute
```

#### Implements

[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md), 
[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_Bounds"></a> Bounds

```csharp
ICamApiCustomAttributeIntegerBounds Bounds { get; }
```

#### Property Value

 [ICamApiCustomAttributeIntegerBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeIntegerBounds.md)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_Description"></a> Description

```csharp
string Description { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_EnumValues"></a> EnumValues

```csharp
ICamApiAttributeIntegerEnumValues EnumValues { get; }
```

#### Property Value

 [ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_InstanceID"></a> InstanceID

```csharp
Guid InstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_IsUntyped"></a> IsUntyped

```csharp
bool IsUntyped { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_ParentInstanceID"></a> ParentInstanceID

```csharp
Guid ParentInstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_ReadOnly"></a> ReadOnly

```csharp
bool ReadOnly { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_Restrictions"></a> Restrictions

```csharp
TAttributeValueRestriction Restrictions { get; set; }
```

#### Property Value

 [TAttributeValueRestriction](CAMAPI.CustomAttributes.TAttributeValueRestriction.md)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_TypeCategoryID"></a> TypeCategoryID

```csharp
Guid TypeCategoryID { get; set; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_TypeID"></a> TypeID

```csharp
Guid TypeID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_Units"></a> Units

```csharp
string Units { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_Value"></a> Value

```csharp
int Value { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_ValueType"></a> ValueType

```csharp
TCustomAttributeValueType ValueType { get; }
```

#### Property Value

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

### <a id="CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

