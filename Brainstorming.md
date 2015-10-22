## Core ##
* OWIN - this allows great flexibility in terms of back-end systems that would be allowed and provides a point of reference for how to mount modules as middleware chains or trees.

## Servers ##
* HttpListener (raw configuration)
* Suave.IO
* Kestrel
* Nowin
* IIS
* NOTE: Should be able to run on all these by leveraging OWIN

## Frameworks ##
* Suave.IO
* Freya
* WebSharper
* Gluon
* NancyFX
* Katana
* ASP.NET MVC 6

## HTTP Contracts ##
* WebSharper
* Gluon
* HTTP media type
  - JSON-LD / Hydra
  - Uber
  - application/collection+json
  - Others?
* Custom media type
* Either of the previous 2 as [WebPack](http://www.bizcoder.com/webpack)s ([example](https://github.com/darrelmiller/WebPackSample))

## Templating ##
* WebSharper (includes a very nice type provider for this)
* FsRazor (needs love to update to current standards)
    * Include the use of HttpHelpers
    * Provide familiarity
* DotLiquid (markdown style)

## Front-End vs. Back-End JS Library ##
* Back-end
    * Run as SPA (preferred, higher responsivity)
    * Mobile-friendly
* Front-End
    * SPA vs. MPA support
    * considerations for routing
    * Library Support
        * reactjs
        * knockoutjs
        * angularjs
        * (material-based JS library *look up name*)
        * WebSharper
* Pull vs. Push
    * HTTP = pull
    * WebSockets (and others) = push
    * Should we favor one over the other?

## Application Flow ##
1. Front-end library would handle calls to API
2. Start off as supporting MPAs with later adding support for SPAs (lift into API) [Q: do we need to choose?]
3. Routing handled by framework

## Database Support ##
* Create abstracted DAL to include support for:
    * Filesystem databases
    * NoSQL databases
        * MongDB
        * CouchDB
    * SQL databases
        * MSSQL
        * MySQL
        * PostgreSQL
* [Q: if targeting microservices, does database support matter?]

## Features ##
* Caching
