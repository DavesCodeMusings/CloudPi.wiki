## Summary
This article demonstrates how you can make adding certificates easy for your users. By using the Nginx container that's already running for redirect and reverse proxy duties, you can serve a simple web page that has links to your root and intermediate certificates and basic instructions for installing them on Android and Windows devices.

## Why?
Unless you have only one or two devices on your home network and everyone is comfortable adding certificates to the devices' root stores, you're going to be spending a bit of time getting things set up for trusting the certificates you issue from your self-hosted certificate authority (CA). With this web-based setup, you can simply tell people to go to http://mypi.home/certs and they can probably figure it out from there.

## How it Works
The HTML shown at the end of this article presents a page with links to certificates and instructions. It also has QR codes for easy access on mobile devices. Users simply follow the link to download the certificates and install them according to the instructions provided.

You need to set up a few things first, though.

Here's the process:
1. Create a _/srv/www/certs_ directory.
2. Copy your domain_CA.crt to _root.crt_ in the certs directory.
3. Copy domain.crt to _intermediate.crt_
4. Create QR codes for the URLs _http://mypi.home/certs/root.crt_ and _http://mypi.home/certs/intermediate.crt_
5. Save the QR images as _root-url.gif_ and _intermediate-url.gif_ respectively.
6. Copy the HTML below into _index.html_

>Obviously, you'll need to customize the hostname and domain for your setup, unless you really did name it _mypi.home_.


And, that's it!

When you're done, your _/certs_ directory should look like this:

```
intermediate-url.gif
root-url.gif
index.html
intermediate.crt
root.crt
```

## Web Page Mark-Up
Save the following as index.html

```
<!DOCTYPE html>

<!--
    Web-based instructions for adding self-hosted CA root and intermediate files to Android and Windows devices.
    QR codes for URLs used in the Android section can be generated on a number of public web sites, including DuckDuckGo.
      https://duckduckgo.com/?t=ffab&q=QR+code+http%3A%2F%2Fmypi.home%2Fcerts%2Froot.crt&ia=answer
-->

<html>

<head>
  <title>HTTPS for MyPi</title>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script>
    function displayOSInstructions(agentString) {
      if (agentString.match(/Android/i)) {
        elements = document.getElementsByClassName('android');
        Array.from(elements).forEach(el => {
          el.open = true;
        });
      }
      if (agentString.match(/Windows/i)) {
        elements = document.getElementsByClassName('windows');
        Array.from(elements).forEach(el => {
          el.open = true;
        });
      }
    }
  </script>
  <style>
    body {
      background: whitesmoke;
      color: dimgray;
      margin: 1em;
      font-family: sans-serif;
    }

    a {
      color: black;
      text-decoration: none;
    }

    a:hover {
      color: black;
      text-decoration: underline;
    }

    h1 {
      color: black;
    }

    summary {
      font-weight: bold;
    }

    details>p {
      margin-left: 1em;
    }

    #windows-link {
      display: none;
    }
  </style>
</head>

<body onload="displayOSInstructions(navigator.userAgent);">
  <h1>HTTPS for Anubis</h1>

  <h2 onclick="displayOSInstructions('android')">Android</h2>

  <details class="android">
    <summary>Root Certificate</summary>
    <p>Scan or tap, download, open file, name it <i>Home_CA</i>, select VPN and apps.</p>
    <p><a href="root.crt"><img src="root-url.gif"></a></p>   <!-- QR code with URL of root certificate. -->
  </details>

  <details class="android">
    <summary>Intermediate Certificate</summary>
    <p>Scan or tap, download, open file, name it <i>Home</i>, select VPN and apps.</p>
    <p><a href="intermediate.crt"><img src="intermediate-url.gif"></a></p>  <!-- QR code with URL of intermediate certificate. -->

  </details>

  <details class="android">
    <summary>Additional Steps for Firefox</summary>
    <ol>
      <li>Go to Settings > About Firefox.</li>
      <li>Tap the Firefox logo five times to enable debug mode.</li>
      <li>Return to Settings.</li>
      <li>Scroll to <i>Secret Settings</i> and tap to enter.</li>
      <li>Find <i>Use third party CA certificates</i> and slide to enable.</li>
      <li>Restart Firefox to enable changes.</li>
    </ol>
  </details>

  <h2 onclick="displayOSInstructions('Windows');">Windows</h2>

  <details class="windows">
    <summary>Root Certificate</summary>
    <ol>
      <li>Download <a href="root.crt">root.crt</a>.</li>
      <li>Open container folder and double-click <i>root.crt</i>.</li>
      <li>Click <i>Install Certificate</i>.</li>
      <li>Choose <i>Current User</i> and <i>Trusted Root Certificate Authorities</i>.</p>
    </ol>
  </details>

  <details class="windows">
    <summary>Intermediate Certificate</summary>
    <ol>
      <li>Download <a href="intermediate.crt">intermediate.crt</a>.</li>
      <li>Open container folder and double-click <i>intermediate.crt</i>.</li>
      <li>Click <i>Install Certificate</i>.</li>
      <li>Choose <i>Current User</i> and <i>Intermediate Certificate Authorities</i>.</p>
    </ol>
  </details>

  <details class="windows">
    <summary>Additional Steps for Firefox</summary>
    <ol>
      <li>Open a new tab.</li>
      <li>Type <i>about:config</i> in the address bar.</li>
      <li>Search for <i>security.enterprise_roots.enabled</i></li>
      <li>Toggle value to <i>true</i>.</li>
      <li>Restart Firefox to enable changes.</li>
    </ol>
  </details>

</body>

</html>
```