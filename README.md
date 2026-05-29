# ipinfo.md

Forked from [ipinfo.tw](https://github.com/PeterDaveHello/ipinfo.tw)

A self-hosted, non-tracking, and ad-free solution to reveal client-side IP info like IP address, country, [AS][1] number/description, and additionally, [user agent][2].


## Usage

### Client side
- `curl https://ipinfo.md`

Without any specified URI, the server will return IP address, country, AS, and user agent.

If you prefer to receive a machine-readable result, use path `/json` (without trailing slash), e.g. `https://ipinfo.md/json`, the result will look like:


#### Endpoints

You can also specify the following URI to retrieve certain info:

- `ip`: IP address
- `country`: Country code and name
- `country_code`: Country code
- `country_name`: Country name
- `as`: AS number and description
- `asn`: AS number
- `as_desc`: AS description
- `user_agent`: User agent string

