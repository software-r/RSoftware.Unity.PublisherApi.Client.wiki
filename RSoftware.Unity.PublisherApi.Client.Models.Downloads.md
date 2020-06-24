## `DownloadsResponse`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Downloads.DownloadsResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `PackageLink[]` | Links |  | 
| `String[][]` | Payload |  | 


## `PackageDownloads`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Downloads.PackageDownloads

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | FirstDownload |  | 
| `DateTimeOffset` | LastDownload |  | 
| `String` | PackageName |  | 
| `Int32` | Quantity |  | 
| `String` | ShortUrl |  | 


## `PackageFilter`

```csharp
public enum RSoftware.Unity.PublisherApi.Client.Models.Downloads.PackageFilter
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `1` | All |  | 
| `2` | Free |  | 
| `3` | Paid |  | 


## `PackageLink`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Downloads.PackageLink

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ShortUrl |  | 


