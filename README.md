# PanchangSaathi MCP

PanchangSaathi gives MCP clients local Hindu calendar readings for supported Indian cities and published temple schedules. The tools identify the location, date, calculation convention and limits of the result.

## Connect

1. Request a trial key using the [MCP setup page](https://panchangsaathi.com/mcp/setup/).
2. Add a remote MCP server to your client using Streamable HTTP and the endpoint below.
3. Set the client’s Authorization header to Bearer followed by your trial key. Store the key using the client’s secret storage.

```text
https://panchangsaathi.com/mcp/
```

The endpoint supports public initialization and tool discovery. Authenticated calls share a 25-call trial allowance across the tools. Choose a client that supports custom headers for remote MCP servers. Contact contact@panchangsaathi.com for setup help.

## Use the tools

| Tool | Example use |
|---|---|
| get_panchang_links | Find Panchang, Hora and Choghadiya pages for Mumbai |
| get_panchang_data | Read tithi, nakshatra and other daily Panchang values |
| get_sunrise_sunset | Get local sunrise and sunset for a city and date |
| get_daily_timings | Check Rahu Kaal and other supported daily windows |
| get_ekadashi_context | Read the supported fasting profile and available parana context |
| get_sankashti_context | Check Sankashti context and lunar timing |
| get_public_feature_catalog | Find public tools and calendar pages |
| get_panchang_guide | Learn how the Panchang and its observance rules work |
| get_temple_timings | Look up sourced darshan, aarti, puja or seva information |

Example prompt: “Use PanchangSaathi to find sunrise, sunset and Rahu Kaal in Mumbai on 14 April 2027. Show the local time zone.”

Example tool call parameters:

```json
{
  "name": "get_panchang_links",
  "arguments": {"city": "mumbai", "date": "2027-04-14"}
}
```

Check a temple’s current announcements before travelling. Fasting and ritual rules can differ by community, and the response identifies the available coverage.

- [PanchangSaathi](https://panchangsaathi.com/)
- [Calculation method](https://panchangsaathi.com/calculation-method/)
- [City-wise Panchang dataset and API reference](https://panchangsaathi.com/panchang-data/)
- [Privacy policy](https://panchangsaathi.com/privacy/)
- [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.sairajanaveen%2Fpanchangsaathi/versions/latest)

### Verify a lunar timing

Request Chennai on `2026-12-13` and convert the UTC lunar instants to `Asia/Kolkata`. The public clock rounds to 9:40 AM moonrise and 9:16 PM moonset. Fasting responses can carry a separate horizon convention for observances. Compare the public values in the [Tamil and Roman Tamil WhatsApp example](https://panchangsaathi.com/share-panchang/?place=1264527&state=25&date=2026-12-13&calendar=tamil&lang=ta&second=ta-Latn).
