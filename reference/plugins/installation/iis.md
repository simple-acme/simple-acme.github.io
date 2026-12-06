---
layout: plugin
plugin: ea6a5be3-f8de-4d27-a6bd-750b619b2ee2
compatibility: Windows (admin only)
settings:
  - Installation.IIS.BindingFlags
examples:
      - 
          name: Typical
          cmd: '[‑‑installationsiteid 14] [‑‑sslport 8443] [‑‑sslipaddress 192.168.0.1]'
---

This plugins manages bindings in the Microsoft IIS web server.

### HTTP binding update algorithm
- Existing HTTPS bindings in *any* web site linked to the previous certificate are updated to use the new certificate when their hostname matches at least one identifier in the new certificate.
  Bindings using the previous certificate with hostnames that do not match the new identifiers are left unchanged and reported as warnings. The previous certificate is then retained in the store because it is still in use.
- Hosts names which are determined to not yet have been covered by any existing binding, will be processed further.
  - All existing HTTPS bindings in *source* site whose hostnames match with the new certificate are updated 
    to use the new certificate. This happens even if they are using certificates issued by other authorities. 
	(Note that if you want to prevent this from happening, you can use the `‑‑excludebindings` switch).
  - If no existing HTTPS binding can be found, a new binding is created.
    - It will create bindings on the specified installation site and fall back to the source site if there is none.
	- It will use port `443` on IP `*` unless different values are specified with the `‑‑sslport` and/or 
	  `‑‑sslipaddress` switches.
  - New bindings will be created or updated for matching host headers with the most specific match. E.g. if you 
    generate a certificate for `a.b.c.com`, the order of preference for the binding creation/change will be:
      1. `a.b.c.com`
      2. `*.b.c.com`
      3. `*.c.com`
      4. `*.com`
      5. `*` (Default/empty binding)
  - If the certificate contains a wildcard domain, the order of preference will be:
      1. `*.a.b.c.com`
      2. `x.a.b.c.com`
  - In both cases, the first preferred option will be created from scratch if none of the later options 
    are available.
  - In some cases the plugin will not be able to (safely) add a new binding on older versions of IIS, e.g. due to
    lack of support for SNI and/or wildcard bindings. In that case the user will have to create them manually. 
	Note that renewals will be automatic after this initial manual setup.

### Ftp binding update algorithm
- Any existing FTP sites linked to the previous certificate are updated to use the new certificate.
- If the Default FTP settings refer to the previous certificate, the defaults are updated to the new certificate.
- The target FTP site will be updated to use the new certificate. If no target is specified, the source site is considered to be the target.

### Installing to multiple sites
Due to the logic described above, it's never required to configure the IIS 
installation step more than once to ensure successful renewal of all bindings whose
hostnames match the new certificate, regardless of how many different sites you have.
Bindings with non-matching hostnames are not updated automatically and may need to be
changed manually. If you have a complicated scenario, you may also need to manually
tune the bindings to your wishes after the initial run.
