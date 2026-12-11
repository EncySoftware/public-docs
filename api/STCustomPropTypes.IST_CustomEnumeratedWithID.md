# <a id="STCustomPropTypes_IST_CustomEnumeratedWithID"></a> Interface IST\_CustomEnumeratedWithID

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[Guid("B77DA23B-BDDE-4752-93F0-D39B0F22CF1F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_CustomEnumeratedWithID : IST_CustomEnumerated
```

#### Implements

[IST\_CustomEnumerated](STCustomPropTypes.IST\_CustomEnumerated.md)

## Properties

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithID_ItemCount"></a> ItemCount

```csharp
int ItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithID_SelectedItem"></a> SelectedItem

```csharp
int SelectedItem { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithID_SelectedItemCaption"></a> SelectedItemCaption

```csharp
string SelectedItemCaption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithID_SelectedItemIcon"></a> SelectedItemIcon

```csharp
string SelectedItemIcon { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithID_GetItemCaption_System_Int32_"></a> GetItemCaption\(int\)

```csharp
string GetItemCaption(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithID_GetItemID_System_Int32_"></a> GetItemID\(int\)

```csharp
string GetItemID(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithID_GetItemIcon_System_Int32_"></a> GetItemIcon\(int\)

```csharp
string GetItemIcon(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

