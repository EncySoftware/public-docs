# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures"></a> Interface ICamIpcModelFormerWithFixtures

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("D0E1F2A3-B4C5-4678-3490-ABCDEF012345")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelFormerWithFixtures
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures_LibraryComponentCount"></a> LibraryComponentCount

```csharp
int LibraryComponentCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures_LibraryComponentFile_System_Int32_"></a> LibraryComponentFile\[int\]

```csharp
string LibraryComponentFile[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures_AddChuck"></a> AddChuck\(\)

```csharp
ICamIpcFixtureConnectorItem AddChuck()
```

#### Returns

 [ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures_AddClamp"></a> AddClamp\(\)

```csharp
ICamIpcFixtureConnectorItem AddClamp()
```

#### Returns

 [ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures_AddNode"></a> AddNode\(\)

```csharp
ICamIpcFixtureNodeItem AddNode()
```

#### Returns

 [ICamIpcFixtureNodeItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureNodeItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures_AddVise"></a> AddVise\(\)

```csharp
ICamIpcFixtureConnectorItem AddVise()
```

#### Returns

 [ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures_FindConnector_System_String_"></a> FindConnector\(string\)

```csharp
ICamIpcFixtureConnectorItem FindConnector(string Caption)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures_ImportComponentFromFile_System_String_"></a> ImportComponentFromFile\(string\)

```csharp
ICamIpcFixtureConnectorItem ImportComponentFromFile(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)

