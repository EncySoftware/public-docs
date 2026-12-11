# <a id="CAMAPI_Macros_ICamApiMacroCommandFieldList"></a> Interface ICamApiMacroCommandFieldList

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9F3A1D62-4C7E-4F0A-9B8D-1C2E3A4B5C6D")]
public interface ICamApiMacroCommandFieldList
```

## Methods

### <a id="CAMAPI_Macros_ICamApiMacroCommandFieldList_GetCount"></a> GetCount\(\)

```csharp
int GetCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Macros_ICamApiMacroCommandFieldList_GetFieldType_System_Int32_"></a> GetFieldType\(int\)

```csharp
TMacroCommandParamType GetFieldType(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TMacroCommandParamType](CAMAPI.Macros.TMacroCommandParamType.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandFieldList_GetKey_System_Int32_"></a> GetKey\(int\)

```csharp
string GetKey(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroCommandFieldList_GetRequired_System_Int32_"></a> GetRequired\(int\)

```csharp
bool GetRequired(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

