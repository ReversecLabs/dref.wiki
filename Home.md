## Introduction

Welcome to the dref wiki!

dref (DNS Rebinding Exploitation Framework) is intended to facilitate research into DNS rebinding attacks and their potential applications to security assessments.

If you're not familiar with DNS rebinding, have a quick read of the [Wikipedia page](https://en.wikipedia.org/wiki/DNS_rebinding) and check out [Robert Hansen's breakdown of the attack on YouTube](https://www.youtube.com/watch?v=FIQGKIE3Fv0).

If you want to deploy dref proceed to the [Setup section](https://github.com/mwrlabs/dref/wiki/Setup).

If you need help, or want to discuss dref and DNS rebinding come 
[![chat on gitter](http://badges.gitter.im/mwrlabs/dref.png)](https://gitter.im/dref/Lobby/)

Use responsibly.

## Limitations

There are several caveats to bypassing the Same-Origin policy with dref.

DNS rebinding does not work:

* over HTTPS
* if services validate the Host header

The stable attack requires browsers to stay more than a minute on the website. The [Fast Rebind](https://github.com/mwrlabs/dref/wiki/payloads#fast-rebind) mode triggers instantly on some browser/OS combinations, but is not guaranteed to work.

On top of this, various tricks used by dref (such as [port scanning from a browser](https://github.com/serain/netmap.js)) are fidgety by nature. Your mileage may vary.

