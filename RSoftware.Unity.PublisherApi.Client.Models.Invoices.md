## `Invoice`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Invoices.Invoice

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | Date |  | 
| `String` | Id |  | 
| `Boolean` | IsRefunded |  | 
| `String` | Package |  | 
| `Int32` | Quantity |  | 
| `String` | RawPrice |  | 
| `InvoiceStatus` | Status |  | 
| `Single` | TotalPrice |  | 


## `InvoiceResponse`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Invoices.InvoiceResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[][]` | Payload |  | 


## `InvoiceStatus`

```csharp
public enum RSoftware.Unity.PublisherApi.Client.Models.Invoices.InvoiceStatus
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `-1` | Unknown |  | 
| `1` | Downloaded |  | 
| `2` | NotDownloaded |  | 
| `3` | AnotherLicense |  | 
| `4` | Refunded |  | 
| `5` | ChargedBack |  | 


