# <a id="CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues"></a> Interface ICamApiAttributeFloatEnumValues

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("8EC00CD7-AB9F-4D0D-BA84-4193D6788B39")]
public interface ICamApiAttributeFloatEnumValues
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues_Extendable"></a> Extendable

```csharp
bool Extendable { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues_Value_System_Int32_"></a> Value\[int\]

```csharp
double Value[int Index] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues_ValueCaption_System_Int32_"></a> ValueCaption\[int\]

```csharp
string ValueCaption[int Index] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues_ValuesCount"></a> ValuesCount

```csharp
int ValuesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues_AddValue_System_Double_System_String_"></a> AddValue\(double, string\)

```csharp
int AddValue(double Value, string Caption)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues_RemoveValue_System_Int32_"></a> RemoveValue\(int\)

```csharp
bool RemoveValue(int ValueIndex)
```

#### Parameters

`ValueIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

