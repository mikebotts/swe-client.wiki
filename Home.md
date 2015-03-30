# OpenSensorHub Client Library - sQuery.js

Welcome to the OpenSensorHub client library -- sQuery.  sQuery is a JavaScript library modeled after jQuery.  It provides API to access SOS endpoint services to gather and drill down service capabilities.  Much like jQuery, plugins can be added to sQuery for different services that you may be adding.

## A Brief Look

**Accessing Capabilities of a SOS Service**

    var myServer = "http://<server>/<alias>";

    S(myServer).getcapabilities(function(c) {
      // Do something with returned capabilities XML.
      // It's that simple!
    });






