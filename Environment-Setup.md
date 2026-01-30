# Local Configuration

Create a local.properties file in the root directory. 
This is used for Sentry, Android signing, and Apple notarization.

## Sentry
- sentryDsn=YOUR_SENTRY_DSN

## Android Signing
- android.storeFile=path/to/keystore.jks 
- android.keyAlias=alias 
- android.keyPassword=password 
- android.storePassword=password

## Mac Notarization
- mac.sign.identity=AppleID
- mac.notarization.appleId=email@example.com 
- mac.notarization.teamId=TEAMID 
- mac.notarization.password=password
