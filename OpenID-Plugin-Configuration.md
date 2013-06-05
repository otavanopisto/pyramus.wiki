# Settings for OpenID plugin

## Normal Google auth

*Set following setting to your System Settings:*

`authentication.OpenID.identifier = https://www.google.com/accounts/o8/id`

## Google Apps

*Set following setting to your System Settings (replace mydomain.com with your real domain name):*

`authentication.OpenID.identifier = https://www.google.com/accounts/o8/site-xrds?hd=mydomain.com`

OpenId requires that you have *http://mydomain.com/openid* and *http://mydomain.com/.well-known/host-meta* -files responding from your domain. 

Contents of this files should be 

openid:
    <?xml version="1.0" encoding="UTF-8"?>
    <xrds:XRDS xmlns:xrds="xri://$xrds" xmlns="xri://$xrd*($v*2.0)">
      <XRD>
        <Service priority="0">
          <Type>http://specs.openid.net/auth/2.0/signon</Type>
          <URI>https://www.google.com/a/mydomain.com/o8/ud?be=o8</URI>
        </Service>
      </XRD>
    </xrds:XRDS>

    Link: <https://www.google.com/accounts/o8/site-xrds?hd=mydomain.com>; rel="describedby http://reltype.google.com/openid/xrd-op"; type="application/xrds+xml"

**Note!** openid -file has to of mime-type *application/xrds+xml*. For example in Apache this can be done by adding following directives into .htaccess -file:
    <Files "openid">
    ForceType application/xrds+xml
    </Files>   