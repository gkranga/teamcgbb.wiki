1. Using your favorite IDE, create a blank Cordova project. This will create the following structure. For Visual Studio 2017 - please refer to [Install Tools for Apache Cordova](https://docs.microsoft.com/en-us/visualstudio/cross-platform/tools-for-cordova/first-steps/installation). To create a fresh Visual Studio environment using Azure refer to [Visual Studio 2017 Development using a VM in Azure](https://blogs.msdn.microsoft.com/visualstudio/2015/01/08/azure-virtual-machine-images-for-visual-studio/)

![Cordova Project Structure](https://github.com/gkranga/teamcgbb/blob/master/cordova%20project%20structure.png)

For an overview of Cordova please refer [here](https://github.com/gkranga/teamcgbb/wiki/Cordova-Basics)
 
2. Open config.xml and add an allow-navigation tag after the first set of <allow-intent.../> tags. (before the <platform> sections). 

`<allow-navigation href="https://<yoursiteurl.azurewebsites.net>" />`

This will enable navigation to your site. 

3. Open index.js in the www\scripts folder, remove all the default code, and replace it with the following code.

        var app = {
            // Application Constructor
            initialize: function() {
            this.bindEvents();
            },
            bindEvents: function() {
            document.addEventListener('deviceready', this.onDeviceReady, false);
            },
        onDeviceReady: function() {
            app.receivedEvent('deviceready');
    
            // Here, we redirect to the web site.
            var targetUrl = "https:// <yoursiteurl.azurewebsites.net>";
            var bkpLink = document.getElementById("bkpLink");
            bkpLink.setAttribute("href", targetUrl);
            bkpLink.text = targetUrl;
            window.location.replace(targetUrl);
            },
        // Note: This code is taken from the Cordova CLI template.
        receivedEvent: function(id) {
            var parentElement = document.getElementById(id);
            var listeningElement = parentElement.querySelector('.listening');
            var receivedElement = parentElement.querySelector('.received');

            listeningElement.setAttribute('style', 'display:none;');
            receivedElement.setAttribute('style', 'display:block;');
    
            console.log('Received Event: ' + id);
        }
        };
    
        app.initialize();

The preceding code sets the URL of the native _WebView _window (using_ window.location.replace_) when Cordova's _deviceReady _event fires. In the _deviceReady _handler, you set the URL to the web site URL.

Most of the remaining code here is from the Cordova CLI blank template, and you don't need to worry about it right now.

4.	Open index.html and replace all the HTML in the \<body> element with the following HTML.

        Verifying connectivity..
        <a id="bkpLink" href="https://<yoursiteurl.azurewebsites.net>""> Site Name</a>
    
        <div class="app">
            <h1>Apache Cordova</h1>
            <div id="deviceready" class="blink">
                <p class="event listening">Connecting to Device</p>
                <p class="event received">Device is Ready</p>
            </div>
        </div>
        <script type="text/javascript" src="cordova.js"></script>
        <script type="text/javascript" src="scripts/index.js"></script>
    

5.	In index.html, replace the default Content-Security-Policy (CSP) \<meta> element with the following <meta> element.

        <meta http-equiv="Content-Security-Policy" content="default-src 'self' data: gap: https://<yoursiteurl.azurewebsites.net> https://ssl.gstatic.com 'unsafe-eval'; style-src 'self' 'unsafe-inline'; media-src *">

By adding the web site URL to the default CSP (https://<yoursiteurl>.azurewebsites.net in this example), you specify that it is a trusted domain, and content from this site will be allowed in your hosted app.

6.	Build and test the app in browser or Device Emulator. 
