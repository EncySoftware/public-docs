# <a id="CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues"></a> Interface ICamApiAttributeStringEnumValues

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("3803148A-770A-4F0A-AD96-C209914AA523")]
public interface ICamApiAttributeStringEnumValues
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues_Extendable"></a> Extendable

```csharp
bool Extendable { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues_Value_System_Int32_"></a> Value\[int\]

```csharp
string Value[int Index] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues_ValueCaption_System_Int32_"></a> ValueCaption\[int\]

```csharp
string ValueCaption[int Index] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues_ValuesCount"></a> ValuesCount

```csharp
int ValuesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues_AddValue_System_String_System_String_"></a> AddValue\(string, string\)

```csharp
int AddValue(string Value, string Caption)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues_RemoveValue_System_Int32_"></a> RemoveValue\(int\)

```csharp
bool RemoveValue(int ValueIndex)
```

#### Parameters

`ValueIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

