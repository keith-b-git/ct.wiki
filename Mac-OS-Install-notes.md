## General setup:
Use perlbrew.
Make sure it's pathed/sourced in .bash_profile or equivalent.

Use cpanm where possible, sudoed usually.

## Troubleshooting:
use `cpanm -v [module]` to view verbose interactive output, and better error messaging. 
Upon failures, look for the actual dependency that failed in the output, then attempt install of just that module with `-v` flag.
In some cases, a hanging module install can be 'ctrl-c' and still continue with the rest.

## Specific issues:
**Prob:**
Some modules (sudo cpanm -v WWW::Mechanize) show this error:
`t/local/back.t ........................... 1/47 Error GETing http://127.0.0.1:57181/: Can't connect to 127.0.0.1:57181 (Connection refused) at t/local/back.t line 53.`

**Fix:**
Comment out IPV6 in /etc/hosts. For more info and possible better fix, https://github.com/trustedsec/ptf/issues/438

***

**Prob:**
sudo cpanm -v XML::Atom > Devel.xs:28:10: fatal error: 'libxml/xmlmemory.h' file not found

**Attempted fix:**
`brew install libxml2`

no dice.