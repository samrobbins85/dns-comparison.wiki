This page can be found at `pages/index.tsx`. It is implemented using [TypeScript](https://www.typescriptlang.org/), which adds types to JavaScript for more reliable code, some more details about this can be found in the typescript section of this wiki.

# Axios timing
Axios is the library that I have used for data fetching in this site. To add a key for the latency of the request, there is a function named `axiosTiming`. A similar idea could be applied to the bulk page, but I have not done this yet. 

# States
This page implements two states, `domain` and `result`. Domain keeps track of the domain that has been typed in by the user and result keeps track of the results returned from the DNS services.

# Axios request

To compare the DNS services, I make requests to the following URLs

* https://Cloudflare-dns.com/dns-query?ct=application/dns-json&type=AAAA&name=
* https://dns.google/resolve?name=
* https://dns.quad9.net:5053/dns-query?name=

For each of these, the URL is appended on the end and the result returned follows a standard. The important thing here is the state key of the response, if it is zero then the domain is resolved, if it is nonzero then it isn't. You can find more about the responses on the [google documentation page](https://developers.google.com/speed/public-dns/docs/doh/json).

# Provider
The rendering of the output for the requests is handled by the provider function. An important thing to note about this is the prop `index`, this should match with the position in the list set in the axios request, for example, if cloudflare is first in the list, then the output for the cloudflare result should have 0 passed as the index prop. 