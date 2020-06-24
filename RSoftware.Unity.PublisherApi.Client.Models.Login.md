## `LoginResult`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Login.LoginResult

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AccessToken |  | 
| `LoginStatus` | Status |  | 
| `TwoFactorAuthData` | TfaResumeData |  | 


## `LoginStatus`

```csharp
public enum RSoftware.Unity.PublisherApi.Client.Models.Login.LoginStatus
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `-1` | Unknown |  | 
| `1` | TFA |  | 
| `2` | Success |  | 


## `TwoFactorAuthData`

```csharp
public class RSoftware.Unity.PublisherApi.Client.Models.Login.TwoFactorAuthData

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ActionUrl |  | 
| `String` | AuthenticityToken |  | 
| `String` | GenesisToken |  | 


