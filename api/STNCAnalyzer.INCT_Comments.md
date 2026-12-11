# <a id="STNCAnalyzer_INCT_Comments"></a> Interface INCT\_Comments

Namespace: [STNCAnalyzer](STNCAnalyzer.md)  
Assembly: STNCAnalyzer.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7605AF43-02D5-412C-BAA8-4B5D2FA94477")]
public interface INCT_Comments
```

## Properties

### <a id="STNCAnalyzer_INCT_Comments_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="STNCAnalyzer_INCT_Comments_Add_System_String_System_String_"></a> Add\(string, string\)

```csharp
int Add(string Open, string Close)
```

#### Parameters

`Open` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Close` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCAnalyzer_INCT_Comments_Delete_System_Int32_"></a> Delete\(int\)

```csharp
void Delete(int Idx)
```

#### Parameters

`Idx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCAnalyzer_INCT_Comments_Get_System_Int32_System_String__System_String__"></a> Get\(int, out string, out string\)

```csharp
void Get(int Idx, out string Open, out string Close)
```

#### Parameters

`Idx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Open` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Close` [string](https://learn.microsoft.com/dotnet/api/system.string)

