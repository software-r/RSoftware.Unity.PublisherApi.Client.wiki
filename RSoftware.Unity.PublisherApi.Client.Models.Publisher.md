## `Category`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Publisher.Category

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | Id |  | 
| `String` | Label |  | 
| `String` | LabelEnglish |  | 
| `String` | Multiple |  | 
| `String` | SlugV2 |  | 


## `Flags`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Publisher.Flags

```

## `LatestInfo`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Publisher.LatestInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Category` | Category |  | 
| `Flags` | Flags |  | 
| `String` | Icon |  | 
| `Int64` | Id |  | 
| `LatestInfoKeyImage` | Images |  | 
| `Int64` | License |  | 
| `Link` | Link |  | 
| `LatestInfoList[]` | Lists |  | 
| `Int64` | PackageVersionId |  | 
| `String` | PublishDate |  | 
| `Publisher` | Publisher |  | 
| `String` | Slug |  | 
| `String` | Title |  | 
| `String` | TitleEnglish |  | 
| `String` | Version |  | 


## `LatestInfoKeyImage`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Publisher.LatestInfoKeyImage

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Icon |  | 
| `String` | Icon25 |  | 
| `String` | Icon75 |  | 


## `LatestInfoList`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Publisher.LatestInfoList

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name |  | 
| `Object` | Overlay |  | 
| `String` | Slug |  | 
| `String` | SlugV2 |  | 


## `Link`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Publisher.Link

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | Id |  | 
| `String` | Type |  | 


## `Publisher`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Publisher.Publisher

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | Id |  | 
| `String` | Label |  | 
| `String` | LabelEnglish |  | 
| `String` | Slug |  | 
| `String` | SupportEmail |  | 
| `String` | SupportUrl |  | 
| `String` | Url |  | 


## `PublisherInfo`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Publisher.PublisherInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Auth |  | 
| `String` | Description |  | 
| `Int64` | Id |  | 
| `PublisherInfoKeyImage` | Images |  | 
| `LatestInfo` | Latest |  | 
| `String` | Name |  | 
| `String` | OrganizationId |  | 
| `String` | PayoutCut |  | 
| `Rating` | Rating |  | 
| `Boolean` | Services |  | 
| `String` | ShortUrl |  | 
| `String` | SupportEmail |  | 
| `String` | SupportUrl |  | 
| `String` | UpdatedAt |  | 
| `String` | Url |  | 


## `PublisherInfoKeyImage`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Publisher.PublisherInfoKeyImage

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Big |  | 
| `String` | Small |  | 


## `Rating`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Publisher.Rating

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | Average |  | 
| `Int64` | Count |  | 


