1. User enters URL
2. Browser
    The browser, acting as the user's gateway to the internet, first checks its cache to see if it already has information about the requested domain.
3. Cache
    If the browser doesn't find the domain in its cache, it turns to the DNS Resolver (🕵‍) for assistance in locating the IP address.
4. DNS Resolver
    It queries the root name server to initiate the process of unraveling the IP address associated with the requested domain.
5. Root Name Server
    Directs the DNS Resolver to the Top-Level Domain (TLD) Name Server, providing a starting point for narrowing down the search.
6. TLD Name Server
    The TLD Name Server further guides the DNS Resolver, redirecting it to the Authoritative Name Server that holds information about the specific domain.
7. Authoritative Name Server
    The Authoritative Name Server holds the key to the kingdom, providing the DNS Resolver with the actual IP address associated with the domain.
8. DNS Resolver
    The DNS Resolver takes this newfound knowledge and joyfully delivers the IP address back to the browser, completing the domain resolution process.
9. Browser initiates TCP Connection
    Now armed with the IP address, the browser establishes a hearty handshake through a TCP connection with the server housing the requested website.
10. Browser sends HTTP Request
11. Server receives HTTP Request
12. Browser receives HTTP Response
13. Browser parses HTML code and renders the web page