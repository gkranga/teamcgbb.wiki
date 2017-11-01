# Step A (Optional) - Try a sample app with Google OAuth2 autentization/authorization

# Spring Security OAuth2 sample app with Google

This is a sample Spring MVC web application which secured by Spring Security.
Instead of using form-based security, it is secured by Spring Security OAuth2 and the OAuth2 provider is Google.

The [google-oauth2.properties](spring-security-mvc-oauth2-google/src/main/resources/google-oauth2.properties) (in `spring-security-mvc-oauth2-google/src/main/resources`) contains the details of the Google application which it uses to authenticate details. Change the values of the following attributes to the values for your application:

- `oauth2.clientId`
- `oauth2.clientSecret`

## Prerequisites

* Java SDK 1.7 or above (Maven 3.3+ requires Java SDK 1.7 or above)
* [Maven](https://maven.apache.org/download.cgi) 3.x

## Working Tasks in this step

1. To register a Google App perform the following steps:
  * Go to https://console.developers.google.com and login with your Google account.
  * If you don't have a project, create a new one from "Create Project" button in the Dashboard and then click into the project.
  * In the menu on the left side select "APIs & auth" --> "Credentials" --> "Create credentials" --> "OAuth client ID".
  * Click "Configure consent screen" button.
    - Email address = your gmail address
    - Product name shown to users = your web application name (e.g. Java Google OAuth2 Test App)
    - Click "Save" button.
  * In the "Create client ID" popup, select the following
	- Application Type = Web Application
    - Name = Java Google OAuth2 Test App 1
	- Authorized Redirect URI = <THE CALL BACK HANDLER>, the URI for your application is `/oauth2/callback` so for local testing you should enter `http://localhost:8080/`*context-path*`/oauth2/callback`
  * In OAuth client popup, copy the client ID and client Secret and update the properties file
  * Make sure you update the mandatory values on the "APIs & auth" --> "Consent screen" page as the application will not work without it.

2. Build & deploy this sample application
  * To build this web application, run the command locally.
    - mvn clean package
  * To run this application locally, run the command locally.
    - mvn jetty:run-war

3. Try to access secured resources
  * When you have a the Google App configured, the Spring application is running, and you navigate to `http://localhost:8080/`*context-path*. It will show a welcome page with a link to a secured page. When you click on this link, you'll be asked to authenticate (if not yet authenticated). This will redirect you to a Google login page. Upon login it will ask you to authorize your application for access to your account to get email and profile data. On successful login it will render the secured HTML page which means the authentication was successful. It will also show some user information (e.g. ID, user name, and email).
