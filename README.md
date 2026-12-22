# Bram Brinkmeier

Security researcher in Germany. I find security flaws in login and access-control software: OAuth, OpenID Connect, SAML and the libraries behind them.
AI makes me faster, and I built the system it runs in. My kit has taken months of tuning: scope checks, fixed rules, more than 1,000 automated tests, and an independent replay and review that try to disprove a finding before it is reported. [How I work with AI](https://brambrinkmeier.com/disprovr/)

- **Six published advisories** in open-source login software, four of them high severity: Zitadel, SimpleSAMLphp and Authlib. [Details and credits](https://brambrinkmeier.com/scoreboard/#published-advisories)
- **Writeup:** [SimpleSAMLphp, a valid signature on the wrong metadata](https://brambrinkmeier.com/writeups/simplesamlphp-mdq-ghsa-f5r3-7fq4-pmfw/)
- **Bug bounty** as `grantzero`: every report on Intigriti, Bugcrowd and HackerOne is counted by outcome in my [track record](https://brambrinkmeier.com/scoreboard/).
- **Disprovr benchmark:** 36 runs, six Claude models, with and without my method. All five models I could measure had a higher median with it; one gain was clearly larger than run-to-run noise. [Results and method](https://brambrinkmeier.com/disprovr/)
- Intigriti challenge 1026: my [Halloween Store write-up](https://brambrinkmeier.com/writeups/halloween-store-intigriti-1026/) was one of three write-up winners.
- Open-source fixes: I wrote the [SimpleSAMLphp patch](https://github.com/simplesamlphp/simplesamlphp/commit/bee3492d2cc29433e2d31bb823aca461262bac7d) for one of those advisories, and two bugs I reported were fixed in Ruby ([1](https://github.com/ruby/ruby/commit/8c62e60f781ad58eebee360852228a72e6ea32c4), [2](https://github.com/ruby/ruby/commit/45c4cafba3b587fb13c1101c1e78cdaeebd15213)).
- My Sentinel rule for repeated failed MFA was merged: [Azure-Sentinel PR #15432](https://github.com/Azure/Azure-Sentinel/pull/15432).
- Free reference: [Entra error codes](https://brambrinkmeier.com/entra/), 118 `AADSTS` pages with KQL.

[brambrinkmeier.com](https://brambrinkmeier.com) · [Contact](https://brambrinkmeier.com/contact/) · [LinkedIn](https://www.linkedin.com/in/brambrinkmeier/) · [X](https://x.com/brambrinkmeier) · [Writeups repo](https://github.com/GrantZero604/security-writeups)
