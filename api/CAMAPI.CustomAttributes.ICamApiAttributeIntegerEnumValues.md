# <a id="CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues"></a> Interface ICamApiAttributeIntegerEnumValues

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[Guid("A375E22A-F935-4E95-A962-3DCA821DD760")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiAttributeIntegerEnumValues
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues_Extendable"></a> Extendable

```csharp
bool Extendable { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues_Value_System_Int32_"></a> Value\[int\]

```csharp
int Value[int Index] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues_ValueCaption_System_Int32_"></a> ValueCaption\[int\]

```csharp
string ValueCaption[int Index] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues_ValuesCount"></a> ValuesCount

```csharp
int ValuesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues_AddValue_System_Int32_System_String_"></a> AddValue\(int, string\)

```csharp
int AddValue(int Value, string Caption)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues_RemoveValue_System_Int32_"></a> RemoveValue\(int\)

```csharp
bool RemoveValue(int ValueIndex)
```

#### Parameters

`ValueIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

