## Using Authentication

Samplers provides authentication with Google, but you will need to [register you Application in Google](https://developers.google.com/identity/sign-in/android/start-integrating). There, follow the steps to **Configure a Google API Console project**. You will need to provide your application's name and package name, and also the SHA-1 hash of your signing certificate.

Once you have registered your application in Google, you have to configure Samplers to enable authentication:
*  **If you are using gradle class generator:**
    You need to configure the params in the [application object](Application):
    * Set the **authenticationEnabled** param to **true** to enable authentication.
    * Set the **authenticationOptional** param to **true** if you want the authentication to be optional, or to **false** if you want the authentication to be required.
    * In the **networkConfiguration** you will need to set the **paramNameUserId** and **paramNameAuthenticationType** params to the param name of the HTTP POST message used to send the user id and authentication type respectively.

*  **If you are instantiating Samplers manually:**
