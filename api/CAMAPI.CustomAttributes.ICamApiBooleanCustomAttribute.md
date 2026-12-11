# <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute"></a> Interface ICamApiBooleanCustomAttribute

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("27D680B3-081F-48AA-9288-47DFAC03D375")]
public interface ICamApiBooleanCustomAttribute : ICamApiCustomAttributeWithValue, ICamApiCustomAttribute
```

#### Implements

[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md), 
[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_Description"></a> Description

```csharp
string Description { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_InstanceID"></a> InstanceID

```csharp
Guid InstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_IsUntyped"></a> IsUntyped

```csharp
bool IsUntyped { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_ParentInstanceID"></a> ParentInstanceID

```csharp
Guid ParentInstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_ReadOnly"></a> ReadOnly

```csharp
bool ReadOnly { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_TypeCategoryID"></a> TypeCategoryID

```csharp
Guid TypeCategoryID { get; set; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_TypeID"></a> TypeID

```csharp
Guid TypeID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_Units"></a> Units

```csharp
string Units { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_Value"></a> Value

```csharp
bool Value { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_ValueType"></a> ValueType

```csharp
TCustomAttributeValueType ValueType { get; }
```

#### Property Value

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

### <a id="CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

