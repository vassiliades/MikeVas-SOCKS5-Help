# MikeVas product Help

Current bilingual Manager/Tunnels guide, generated from the application guide.json, plus current Connect, Keeper and Workspaces guides. No application credentials, personal configurations or binaries belong here.

- [Manager / Tunnels](https://vassiliades.github.io/MikeVas-SOCKS5-Help/)
- [Connect](https://vassiliades.github.io/MikeVas-SOCKS5-Help/connect.html)
- [Keeper](https://vassiliades.github.io/MikeVas-SOCKS5-Help/keeper.html)
- [Workspaces](https://vassiliades.github.io/MikeVas-SOCKS5-Help/workspaces.html)
- [Installation](install.html), [daily procedures](procedures.html), [server](server.html), [Network Drives](drives.html), [permissions](permissions.html), [privacy](privacy.html).

## How the pages are made

Do not edit the pages here, except `server.html`. Change the source document in its repository, then build all pages with `tools/build_help_site.py` of MikeVas_SOCKS5 (its first lines list the source of each page) and open a pull request. The tool stops when a page would publish an internal address or name. `tools/release.py publish` changes only the version lines, by itself.

This site is public. Never post unsanitized logs or tokens in public issues.
