This is an automated email configuration discovery API. It performs more than 5 different configuration discovery methods simultaneously to support the maximum count of email providers.
You can find an email server's configuration with these 3 different methods:
### Discover without validation
The simplest way to discover email configuration is calling [discoverEmailConfig](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#discoveremailconfig) method:
```java
EmailAccountConfigList configList = api.discoverEmailConfig(
    new DiscoverEmailConfigRequestData("example@gmail.com", false));
```
This method performs email configuration discovery using all methods that do not require validation. All methods invoked in parallel and the best result is returned to the user.
`DiscoverEmailConfigRequest` contains one extra field - `fastProcessing`. This field determines that there is no need for the best possible result. If `fastProcessing` is set to `true`, service will also run all discover methods in parallel and return the first successful result without waiting for others:
```java
EmailAccountConfigList configList = api.discoverEmailConfig(
    new DiscoverEmailConfigRequestData("example@gmail.com", true));
```
`discoverEmailConfig` returns list of `EmailAccountConfig` objects. Use reference documentation to see list of available configuration fields: [EmailAccountConfig reference](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailAccountConfig.md)
`ExtraInfo` field contains extra information like OWA or EWS urls, enable protocol instructions, etc.
For example, to print IMAP configuration for Gmail to console:
```java
for (EmailAccountConfig config : configList.getValue()) {
    if (config.getProtocolType().equals("IMAP"))
        System.out.println(config.toString());
}
```
This code will print text like:
```
class EmailAccountConfig {
    displayName: gmail.com
    protocolType: IMAP
    host: imap.gmail.com
    port: 993
    socketType: SSLAuto
    authenticationTypes: []
    extraInfo: []
    isValidated: false
}
```

### Discover with validation
To discover email configuration with validation, use methods [discoverEmailConfigOauth](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#discoveremailconfigoauth) and [discoverEmailConfigPassword](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#discoveremailconfigpassword).
These methods use all algorithms from `discoverEmailConfig` and some extra. Also, the discovered configuration will be validated, if it is possible. Service will try to connect to all discovered protocols using provided auth data.
#### Discover using password
To discover email configuration using password authentication use [discoverEmailConfigPassword](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#discoveremailconfigpassword) method:
```java
EmailAccountConfigList configList = api.discoverEmailConfigPassword(
    new DiscoverEmailConfigPasswordRequestData(
        (DiscoverEmailConfigPassword) new DiscoverEmailConfigPassword()
            .password("example.password")
            .address("example@gmail.com")
            .fastProcessing(true)));
```
You can also provide `login` if it is not same as `address`.
#### Discover using OAuth 2.0
To discover email configuration using OAuth 2.0 use [discoverEmailConfigOauth](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#discoveremailconfigoauth) method:
```java
EmailAccountConfigList configList = api.discoverEmailConfigOauth(
    new DiscoverEmailConfigOauthRequestData(
        (DiscoverEmailConfigOauth) new DiscoverEmailConfigOauth()
            .clientId("your client id")
            .clientSecret("your client secret")
            .refreshToken("your refresh token")
            .address("example@gmail.com")
            .fastProcessing(true)));
```
You can provide `login` if it is not same as `address`. You can also provide `requestUrl` (an URL to obtain an access token). For some servers `requestUrl` is discovered automatically.