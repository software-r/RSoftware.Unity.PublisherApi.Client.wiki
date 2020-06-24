## `Package`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Packages.Package

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AverageRating |  | 
| `Int32` | CategoryId |  | 
| `String` | CountRatings |  | 
| `Int32` | Id |  | 
| `String` | ManagementFlags |  | 
| `String` | Name |  | 
| `String` | ShortUrl |  | 
| `PackageVersion[]` | Versions |  | 


## `PackagesInfo`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Packages.PackagesInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Package[]` | Packages |  | 
| `Int64` | PublisherId |  | 
| `String` | PublisherName |  | 
| `Int32` | TermsAccepted |  | 
| `Int32` | TermsCurrent |  | 


## `PackageVersion`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Packages.PackageVersion

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | CategoryId |  | 
| `DateTimeOffset` | Created |  | 
| `Int32` | Id |  | 
| `DateTimeOffset` | Modified |  | 
| `String` | Name |  | 
| `String` | Notes |  | 
| `Int32` | PackageId |  | 
| `Int32` | PackageVersionId |  | 
| `Single` | Price |  | 
| `DateTimeOffset` | Published |  | 
| `String` | RawPrice |  | 
| `String` | RawStatus |  | 
| `Int64` | Size |  | 
| `VersionStatus` | Status |  | 
| `String` | VersionName |  | 


## `VersionStatus`

```csharp
public enum RSoftware.Unity.PublisherApi.Client.Models.Packages.VersionStatus
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `-1` | Unknown |  | 
| `1` | Error |  | 
| `2` | Draft |  | 
| `3` | Pending |  | 
| `4` | Declined |  | 
| `5` | Published |  | 


