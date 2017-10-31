Here are some important guidelines for Apache Cordova

## Directory Structure

    myapp/
    |-- config.xml
    |-- hooks/
    |-- merges/
    | | |-- android/
    | | |-- windows/
    | | |-- ios/
    |-- www/
    |-- platforms/
    | |-- android/
    | |-- windows/
    | |-- ios/
    |-- plugins/
      |--cordova-plugin-camera/

## Important Files
### config.xml
Configures your application and allows you to customize the behavior of your project

### www/
Contains the project's web artifacts, such as .html, .css and .js files. As a cordova application developer, most of your code and assets will go here. They will be copied on a cordova prepare to each platform's www directory

### platforms/
Contains all the source code and build scripts for the platforms that you add to your project.

## Supported Platforms
* Android
* iOS
* Windows (8.1, Phone 8.1, UWP - Windows 10)
* Blackberry10
* Ubuntu
* Browser

