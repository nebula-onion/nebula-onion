<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header-light.svg" alt="Nebula. Applications for the Tor network." width="100%">
  </picture>
</p>

Welcome to the official GitHub profile of Nebula. We design, build and run our own services for the Tor network: a search engine, a chat platform, a wallet and hosting.

**Our goal is to build the #1 search engine, chat, wallet and hosting service on Tor.** Every Nebula service is made to work well in Tor Browser, with JavaScript on or off.

## Our projects

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/search.svg" width="44" height="44" alt=""><br>
      <b>Nebula Search Engine</b><br>
      Search and directory for onion services.
      <ul>
        <li>Crawler that runs through Tor, with uptime checks and mirror detection</li>
        <li>Full-text search, categories, and verified or scam badges</li>
        <li>Child-safety filter that is always on, plus block lists</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <img src="assets/chat.svg" width="44" height="44" alt=""><br>
      <b>Nebula Chat</b><br>
      Live chat rooms on an onion address.
      <ul>
        <li>Topic rooms, password-protected rooms and direct messages</li>
        <li>PGP keys on member profiles</li>
        <li>Moderation tools, support desk and database backups</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/wallet.svg" width="44" height="44" alt=""><br>
      <b>Nebula Wallet</b><br>
      Custodial wallet for several cryptocurrencies.
      <ul>
        <li>Double-entry ledger with exact integer amounts</li>
        <li>Split Send: one transfer to several recipients, itemised on the receipt</li>
        <li>Approval queue, scheduled transfers and a proof-of-reserves report</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <img src="assets/hosting.svg" width="44" height="44" alt=""><br>
      <b>Nebula Hosting</b><br>
      Hosting for onion services.
      <ul>
        <li>Accounts without a name, email address or phone number</li>
        <li>Orders, renewals and cryptocurrency invoices</li>
        <li>Encrypted support conversations</li>
      </ul>
    </td>
  </tr>
</table>

## How we build

- **Server-rendered first.** Pages come from the server, and JavaScript only adds convenience.
- **Local assets.** Fonts, icons and scripts are served by the application itself.
- **Tested before release.** Each project has its own automated test suite and goes through internal security reviews. These are not independent audits.

## Technology

| Area | Tools |
| --- | --- |
| Backend | PHP 8, MariaDB / MySQL |
| Server | Tor onion services |
| Frontend | HTML, CSS, JavaScript as an optional layer |
| Setup and testing | Python, PHP |
| Security | OpenPGP, Argon2id, Content Security Policy, prepared statements |

## Status

| Project | Version | Stage |
| --- | --- | --- |
| Nebula Search Engine | 11 | Active development |
| Nebula Chat | 11.1.0 | Preparing for launch |
| Nebula Wallet | 2.2.0 | Preparing for launch |
| Nebula Hosting | 1.1.1 | Preparing for launch |

## Ownership

All Nebula projects are developed and owned by Nebula. They are proprietary and closed source, and they are not offered for download, resale or self-hosting.

© 2026 Nebula. All rights reserved.
