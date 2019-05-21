Developers often implement token cache management in the application layer, where it clutters up business logic with cache management boilerplate.

`TokenCachingHandler` is meant to get around these problems by becoming part of the `HttpClient` that needs authorization tokens.

## Step 1: create an object that implements `ITokenProvider`
`ITokenProvider` requires exactly one method:

```csharp
Task<JwtSecurityToken> GetTokenAsync(CancellationToken ct);
```

_How_ you get that token is up to you. I suggest keeping this as simple as possible. Common scenarios:
* An object that reads an evergreen token out of a database
* An object that makes a web service call to a token provider like Auth0
* An object that calls a cloud service like Amazon STS

Here is an example whose constructor signature resembles that of an Auth0 implementation:

```csharp
var tokenProvider = new SomeTokenProvider(
    someBasicHttpClient: new HttpClient(),
    clientId: "my-client-id",
    clientSecret: "my-secret",
    grantType: "client_credentials",
    scope: "my_client_scope");
```

_Do not implement caching in this object_.

## Step 2: Instantiate the `TokenCache`

```csharp
var myAppCancellationToken = new CancellationToken();
var safetyBuffer = TimeSpan.FromSeconds(20);
var tokenCache = new TokenCache(tokenProvider, safetyBuffer, myAppCancellationToken);
```

## Step 3: Create the `BearerTokenCachingHandler`

This is the component that delegates getting and refreshing to the `TokenCache` object from step 2.

```csharp
var tokenCachingHandler = new BearerTokenCachingHandler(new HttpClientHandler(), tokenCache);
var theHttpClientThatNeedsTokens = new HttpClient(tokenCachingHandler);
```

## Step 4: Use the `HttpClient` in your application as usual

With the token caching handler, your application code looks like application code:

```csharp
var someData = theHttpClientThatNeedsTokens.GetAsync("whatever");
```

The token will be automatically refreshed behind the scenes when it expires.