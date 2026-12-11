# <a id="CAMAPI_Extension_PLM_IPLMItemAttributes"></a> Interface IPLMItemAttributes

Namespace: [CAMAPI.Extension.PLM](CAMAPI.Extension.PLM.md)  
Assembly: CAMAPI.Extension.PLM.dll  

```csharp
[Guid("B1DA7C0C-4FC7-4CF0-8F53-FFBB1924BD6E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IPLMItemAttributes
```

## Properties

### <a id="CAMAPI_Extension_PLM_IPLMItemAttributes_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extension_PLM_IPLMItemAttributes_Values_System_String_"></a> Values\[string\]

```csharp
string Values[string Id] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Extension_PLM_IPLMItemAttributes_Add_System_String_System_String_"></a> Add\(string, string\)

```csharp
void Add(string Id, string Value)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMItemAttributes_Exists_System_String_"></a> Exists\(string\)

```csharp
bool Exists(string Id)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extension_PLM_IPLMItemAttributes_Remove_System_String_"></a> Remove\(string\)

```csharp
void Remove(string Id)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

