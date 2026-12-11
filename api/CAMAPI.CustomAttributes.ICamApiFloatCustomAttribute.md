# <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute"></a> Interface ICamApiFloatCustomAttribute

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E41D192D-8F10-4370-9ED1-8E4F2E64F144")]
public interface ICamApiFloatCustomAttribute : ICamApiCustomAttributeWithValue, ICamApiCustomAttribute
```

#### Implements

[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md), 
[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_Bounds"></a> Bounds

```csharp
ICamApiCustomAttributeFloatBounds Bounds { get; }
```

#### Property Value

 [ICamApiCustomAttributeFloatBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeFloatBounds.md)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_Description"></a> Description

```csharp
string Description { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_EnumValues"></a> EnumValues

```csharp
ICamApiAttributeFloatEnumValues EnumValues { get; }
```

#### Property Value

 [ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_InstanceID"></a> InstanceID

```csharp
Guid InstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_IsUntyped"></a> IsUntyped

```csharp
bool IsUntyped { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_ParentInstanceID"></a> ParentInstanceID

```csharp
Guid ParentInstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_ReadOnly"></a> ReadOnly

```csharp
bool ReadOnly { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_Restrictions"></a> Restrictions

```csharp
TAttributeValueRestriction Restrictions { get; set; }
```

#### Property Value

 [TAttributeValueRestriction](CAMAPI.CustomAttributes.TAttributeValueRestriction.md)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_TypeCategoryID"></a> TypeCategoryID

```csharp
Guid TypeCategoryID { get; set; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_TypeID"></a> TypeID

```csharp
Guid TypeID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_Units"></a> Units

```csharp
string Units { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_Value"></a> Value

```csharp
double Value { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_ValueType"></a> ValueType

```csharp
TCustomAttributeValueType ValueType { get; }
```

#### Property Value

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

### <a id="CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

