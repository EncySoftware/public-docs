# <a id="STGeomApiTypes_ISGFMetaWriter"></a> Interface ISGFMetaWriter

Namespace: [STGeomApiTypes](STGeomApiTypes.md)  
Assembly: STGeomApiTypes.dll  

```csharp
[Guid("4EDB5F9A-A46C-4158-9C52-FAAA35E4CEA5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ISGFMetaWriter
```

## Methods

### <a id="STGeomApiTypes_ISGFMetaWriter_AddBolPair_System_String_System_Boolean_"></a> AddBolPair\(string, bool\)

```csharp
bool AddBolPair(string AKey, bool AValue)
```

#### Parameters

`AKey` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_AddBolValue_System_Boolean_"></a> AddBolValue\(bool\)

```csharp
bool AddBolValue(bool AValue)
```

#### Parameters

`AValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_AddFltPair_System_String_System_Double_"></a> AddFltPair\(string, double\)

```csharp
bool AddFltPair(string AKey, double AValue)
```

#### Parameters

`AKey` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_AddFltValue_System_Double_"></a> AddFltValue\(double\)

```csharp
bool AddFltValue(double AValue)
```

#### Parameters

`AValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_AddIntPair_System_String_System_Int32_"></a> AddIntPair\(string, int\)

```csharp
bool AddIntPair(string AKey, int AValue)
```

#### Parameters

`AKey` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AValue` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_AddIntValue_System_Int32_"></a> AddIntValue\(int\)

```csharp
bool AddIntValue(int AValue)
```

#### Parameters

`AValue` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_AddStrPair_System_String_System_String_"></a> AddStrPair\(string, string\)

```csharp
bool AddStrPair(string AKey, string AValue)
```

#### Parameters

`AKey` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_AddStrValue_System_String_"></a> AddStrValue\(string\)

```csharp
bool AddStrValue(string AValue)
```

#### Parameters

`AValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_BeginArray_System_String_"></a> BeginArray\(string\)

```csharp
bool BeginArray(string ArrayID)
```

#### Parameters

`ArrayID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_BeginObject_System_String_"></a> BeginObject\(string\)

```csharp
bool BeginObject(string ObjectID)
```

#### Parameters

`ObjectID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_EndArray"></a> EndArray\(\)

```csharp
bool EndArray()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISGFMetaWriter_EndObject"></a> EndObject\(\)

```csharp
bool EndObject()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

