## Configuring subdomain like region.azurebootcamp.net

- Login to [Global Site](http://global.azurebootcamp.net)
- Select your host (say, singapore.azurebootcamp.net) and add CNAME to your Azure WebApp (like, azurebootcamp2016.azurewebsites.net/**your-location**)
- Now access sub-domain website (say, singapore.azurebootcamp.net) and it will route to azurebootcamp2016.azurewebsites.net/Singapore

So **NO** deployment is required for each regional instance