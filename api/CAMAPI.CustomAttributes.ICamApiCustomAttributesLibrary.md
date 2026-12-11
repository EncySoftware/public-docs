# <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary"></a> Interface ICamApiCustomAttributesLibrary

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("CA49DE69-1E88-4E8A-BCF6-9D787BE731A1")]
public interface ICamApiCustomAttributesLibrary
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary_Attributes"></a> Attributes

```csharp
ICamApiCustomAttributesCollection Attributes { get; }
```

#### Property Value

 [ICamApiCustomAttributesCollection](CAMAPI.CustomAttributes.ICamApiCustomAttributesCollection.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary_FileName"></a> FileName

```csharp
string FileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary_InFileUpdateStamp"></a> InFileUpdateStamp

```csharp
long InFileUpdateStamp { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary_LibraryID"></a> LibraryID

```csharp
Guid LibraryID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary_LibraryVersion"></a> LibraryVersion

```csharp
int LibraryVersion { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary_UpdateStamp"></a> UpdateStamp

```csharp
long UpdateStamp { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

