# <a id="STCustomPropTypes_IST_CustomEnumerated"></a> Interface IST\_CustomEnumerated

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[Guid("D13097AC-52D2-415C-9923-682126E58991")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_CustomEnumerated
```

## Properties

### <a id="STCustomPropTypes_IST_CustomEnumerated_ItemCount"></a> ItemCount

```csharp
int ItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_CustomEnumerated_SelectedItem"></a> SelectedItem

```csharp
int SelectedItem { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_CustomEnumerated_SelectedItemCaption"></a> SelectedItemCaption

```csharp
string SelectedItemCaption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumerated_SelectedItemIcon"></a> SelectedItemIcon

```csharp
string SelectedItemIcon { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="STCustomPropTypes_IST_CustomEnumerated_GetItemCaption_System_Int32_"></a> GetItemCaption\(int\)

```csharp
string GetItemCaption(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumerated_GetItemIcon_System_Int32_"></a> GetItemIcon\(int\)

```csharp
string GetItemIcon(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

