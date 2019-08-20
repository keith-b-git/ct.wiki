## General setup:
Use perlbrew.
Make sure it's pathed/sourced in .bash_profile or equivalent.

Use cpanm where possible, sudoed usually.

## Specific issues:
**Prob:**
Some modules (sudo cpanm -v WWW::Mechanize) show this error:
`t/local/back.t ........................... 1/47 Error GETing http://127.0.0.1:57181/: Can't connect to 127.0.0.1:57181 (Connection refused) at t/local/back.t line 53.`
**Fix: **
Comment out IPV6 in /etc/hosts. For more info and possible better fix, https://github.com/trustedsec/ptf/issues/438