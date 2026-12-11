# <a id="CAMAPI_TechOperation_ICamApiUserParametersList"></a> Interface ICamApiUserParametersList

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("58552FE9-2A1E-44EF-AB4B-E90FA21D7317")]
public interface ICamApiUserParametersList
```

## Properties

### <a id="CAMAPI_TechOperation_ICamApiUserParametersList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_TechOperation_ICamApiUserParametersList_Add_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Add\(string, string, string, out TResultStatus\)

```csharp
ICamApiUserParameter Add(string Name, string Value, string Comment, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiUserParameter](CAMAPI.TechOperation.ICamApiUserParameter.md)

### <a id="CAMAPI_TechOperation_ICamApiUserParametersList_Delete_System_String_"></a> Delete\(string\)

```csharp
bool Delete(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiUserParametersList_FindByName_System_String_"></a> FindByName\(string\)

```csharp
ICamApiUserParameter FindByName(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiUserParameter](CAMAPI.TechOperation.ICamApiUserParameter.md)

### <a id="CAMAPI_TechOperation_ICamApiUserParametersList_GetItem_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetItem\(int, out TResultStatus\)

```csharp
ICamApiUserParameter GetItem(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiUserParameter](CAMAPI.TechOperation.ICamApiUserParameter.md)

### <a id="CAMAPI_TechOperation_ICamApiUserParametersList_IndexOf_System_String_"></a> IndexOf\(string\)

```csharp
int IndexOf(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

