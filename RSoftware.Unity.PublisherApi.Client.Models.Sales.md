## `SalesPackageIncome`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Sales.SalesPackageIncome

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | RawNet |  | 
| `String` | ShortUrl |  | 


## `SalesPackageInfo`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Sales.SalesPackageInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Chargebacks |  | 
| `DateTimeOffset` | FirstPurchase |  | 
| `Single` | Gross |  | 
| `DateTimeOffset` | LastPurchase |  | 
| `Single` | Net |  | 
| `String` | PackageName |  | 
| `Single` | Price |  | 
| `Int32` | Quantity |  | 
| `String` | RawGross |  | 
| `String` | RawNet |  | 
| `String` | RawPrice |  | 
| `Int32` | Refunds |  | 
| `String` | ShortUrl |  | 


## `SalesPeriod`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Sales.SalesPeriod

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name |  | 
| `String` | RawValue |  | 
| `DateTimeOffset` | Value |  | 


## `SalesPeriodInfo`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Sales.SalesPeriodInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Single` | Gross |  | 
| `Single` | Net |  | 
| `List<SalesPackageInfo>` | Packages |  | 
| `Single` | PayoutCut |  | 


## `SalesPeriodsResponse`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Sales.SalesPeriodsResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `SalesPeriod[]` | Periods |  | 


