## `IPublisherApiClient`

```csharp
public interface RSoftware.Unity.PublisherApi.Client.IPublisherApiClient

```

## `PublisherApiClient`

```csharp
public class RSoftware.Unity.PublisherApi.Client.PublisherApiClient
    : IPublisherApiClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsLoggedIn |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PackageDownloads[]>` | GetDownloadsAsync(`DateTimeOffset` period, `PackageFilter` filter = All) |  | 
| `Task<PackagesInfo>` | GetPackagesInfoAsync() |  | 
| `Task<PublisherInfo>` | GetPublisherInfoAsync() |  | 
| `Task<Revenue[]>` | GetRevenueAsync() |  | 
| `Task<SalesPeriodInfo>` | GetSalesAsync(`SalesPeriod` period) |  | 
| `Task<SalesPeriodInfo>` | GetSalesAsync(`DateTimeOffset` period) |  | 
| `Task<SalesPeriod[]>` | GetSalesPeriodsAsync() |  | 
| `Task<Account[]>` | GetUserAccountsAsync() |  | 
| `Task<UserInfo>` | GetUserInfoAsync() |  | 
| `Task<Voucher[]>` | GetVouchersAsync() |  | 
| `Task<LoginResult>` | LoginAsync(`String` username, `String` password, `TwoFactorAuthData` tfaResumeData = null, `String` tfaCode = null) |  | 
| `Task<LoginResult>` | LoginAsync(`TwoFactorAuthData` tfaResumeData, `String` tfaCode) |  | 
| `void` | LoginWithTokenAsync(`String` token) |  | 
| `Task` | LogoutAsync() |  | 
| `Task<Invoice[]>` | VerifyInvoicesAsync(`String[]` invoices) |  | 
| `Task<Invoice[]>` | VerifyInvoicesByApiKeyAsync(`String` apiKey, `String[]` invoices) |  | 


