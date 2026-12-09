# NemesIIS exposure checker

A safe, remote checker for **CVE-2026-142748 ("NemesIIS")**.

**Author:** Manit Sahib, [Cytadel - Offensive Assurance](https://cytadel.co.uk)

## What is NemesIIS?

NemesIIS is a critical flaw in classic ASP.NET, the web framework that runs on
.NET Framework inside Microsoft IIS. It lets an attacker run code on the server
with a single web request and no login. Microsoft released a fix on
8 December 2026. ASP.NET Core is not affected.

## What does the checker do?

You give it a web host. It tells you whether that host is exposed.

It works by sending **five ordinary web requests** to the host and reading the
replies. From those it works out three things:

1. **Is classic ASP.NET running here?** It looks at response headers, cookies
   and error pages.
2. **Is it patched?** Many servers print their ASP.NET build number at the
   bottom of an error page. If the checker sees one, it compares it to the
   build Microsoft fixed the flaw in.
3. **Can it be patched at all?** Windows Server 2012 and 2012 R2 have no fix.
   The checker spots those from the IIS version.

It then gives one clear verdict per host.

It is a **detector, not an exploit**. It never sends an attack request, and a
built-in guard blocks any request that looks like one.

## Quick start

You need Python 3.9 or later. There is nothing to install.

Check one host:

```
python3 check_nemesiis.py www.example.com
```

Check a list of hosts (one per line in `targets.txt`) and save the results:

```
python3 check_nemesiis.py -f targets.txt -o nemesiis-results
```

See every option:

```
python3 check_nemesiis.py --help
```

A full walkthrough is in [USAGE.md](USAGE.md).

## Example output

```
VERDICT                 TARGET              BUILD FOUND  FIXED BUILD  WINDOWS               REASON
VULNERABLE              portal.example.com  4.8.4797.0   4.8.4813.0   Server 2016 or later  build below fix (4.8.4797.0 found, fixed in 4.8.4813.0)
POTENTIALLY VULNERABLE  www.example.com     -            -            Server 2016 or later  classic ASP.NET confirmed, build hidden, check on host
NOT AFFECTED            shop.example.com    -            -            -                     no IIS or ASP.NET found (a proxy or WAF can hide it)
```

## What the verdicts mean

| Verdict | Meaning | What to do |
|---|---|---|
| `VULNERABLE` | The build is older than the fix, or the host runs classic ASP.NET on a Windows release with no fix. | Patch and restart IIS. If there is no fix, take it off the internet, add a WAF rule, or migrate. |
| `POTENTIALLY VULNERABLE` | Classic ASP.NET is running, but the build number is hidden. | Check the patch level on the server itself. |
| `UNCONFIRMED` | IIS is there, with only weak signs of ASP.NET. | Check on the server, at lower priority. |
| `PATCHED` | The build is at or above the fix. | Nothing urgent. Confirm on the server if the host matters. |
| `NOT AFFECTED` | ASP.NET Core, or no IIS or ASP.NET found. | Nothing, unless a proxy or WAF is hiding the server. |
| `UNREACHABLE` | The host did not answer. | Check the host name and port. |

## Is it safe to run?

Yes. These are the only five requests it sends to each host, 0.3 seconds apart:

| Request | Why |
|---|---|
| `/` | Read the headers, cookies and page |
| `/cyt<random>.aspx` | A page that does not exist, to see the ASP.NET error page |
| `/WebResource.axd` | A handler built into classic ASP.NET |
| `/trace.axd` | Another built-in handler |
| `/cyt<random>:x` | Classic ASP.NET rejects a colon in the path in a recognisable way |

No login, no data sent, no redirects followed, and no request that resembles
the attack. Only run it against hosts you own or are authorised to test.

## Limits

- **It shows exposure, not exploitability.** It never attempts the attack, so
  it cannot prove a host can be compromised.
- **Build verdicts are indicative.** `VULNERABLE` and `PATCHED` come from the
  build number on an error page. Confirm the file version of `System.Web.dll`
  on the server before treating either as final.
- **The fixed-build numbers are not yet verified** against Microsoft's
  advisory. They came from secondary reporting. Check them before relying on a
  verdict.
- **Many servers hide their build number,** so `POTENTIALLY VULNERABLE` is the
  most common result.
- **A proxy, CDN or WAF in front of a server can hide it** and produce
  `NOT AFFECTED`.
- **TLS certificates are not verified,** because internet-facing hosts often
  have invalid ones.
- Tested against local mock servers and one real IIS host so far.

## Files

| File | What it is |
|---|---|
| `check_nemesiis.py` | The checker. A single file, standard library only. |
| `USAGE.md` | Step-by-step guide, options and troubleshooting. |
| `README.md` | This page. |

## Author

Manit Sahib, Cytadel - Offensive Assurance, [cytadel.co.uk](https://cytadel.co.uk)
