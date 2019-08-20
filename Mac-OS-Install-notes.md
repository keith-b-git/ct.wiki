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

no dice. Tried to move file: `mv lib/ClubTriumph/View/FEED.pm lib/ClubTriumph/View/_FEED.pm`. 
Nope. 

**Fix:**
Deleted file

***

**Prob:**
`Can't locate object method "regno" via package "registers" (perhaps you forgot to load "registers"?) at /Users/ben/Sites/ClubTriumph/script/../lib/ClubTriumph/Form/HTMLcontent.pm line 15, <DATA> line 290.`  

**Fix:** 
commented `has_field 'registers' => (type => 'Select',multiple => 1,label_column => registers -> regno);` in lib/ClubTriumph/Form/HTMLcontent.pm line 15. 

***

**Prob:**
```
Couldn't instantiate component "ClubTriumph::Model::ClubTriumphDB", 
"{UNKNOWN}: Can't locate XML/Feed.pm in @INC (you may need to install the XML::Feed module)
(@INC contains: /Users/ben/Sites/ClubTriumph/script/../lib /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/site_perl/5.28.0/darwin-2level /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/site_perl/5.28.0 /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/5.28.0/darwin-2level /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/5.28.0) at /Users/ben/Sites/ClubTriumph/script/../lib/ClubTriumph/Schema/Result/Member.pm line 731, <DATA> line 290.
```

**Fix:**
Comment whole `update_blogs` method in `lib/ClubTriumph/Schema/Result/Member.pm`

***

**Prob:**
```
Couldn't instantiate component "ClubTriumph::Model::ClubTriumphDB", 
"{UNKNOWN}: Can't locate Geo/Coder/All.pm in @INC (you may need to install the Geo::Coder::All module)
(@INC contains: /Users/ben/Sites/ClubTriumph/script/../lib /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/site_perl/5.28.0/darwin-2level /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/site_perl/5.28.0 /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/5.28.0/darwin-2level /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/5.28.0) at /Users/ben/Sites/ClubTriumph/script/../lib/ClubTriumph/Schema/Result/Member.pm line 776, <DATA> line 290.
```

**Fix:**
Replace `location` method in 'lib/ClubTriumph/Schema/Result/Member.pm' with: 
```
sub location {
	my $self = $_[0];
	return
}
```

***

**Prob:**
Catalyst::Controller::Imager - Imager::File::GIF fails.  
```
Can't locate package Catalyst::Controller::Imager for @ClubTriumph::Controller::Image::ISA at /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/site_perl/5.28.0/darwin-2level/Class/MOP/Class.pm line 957, <DATA> line 290.
Invalid CODE attributes: Action : Args(0) at /Users/ben/Sites/ClubTriumph/script/../lib/ClubTriumph/Controller/Image.pm line 61.
```
```
Configuring Imager-File-GIF-0.95 ... GIF: building independently
GIF: main: includes not found - libraries not found
GIF: Checking if the compiler can find them on its own
Warning (mostly harmless): No library found for -lgif
GIF: Test code failed: Can't link/include 'gif_lib.h', 'stdio.h', 'errno.h', 'string.h', 'gif'
OS unsupported: GIF libraries or headers not found
```

**No fix yet:**
Deleted 'lib/ClubTriumph/Controller/Image.pm' in order to proceed.

***

Prob:
`perl script/clubtriumph_server.pl` results in:
```
"my" variable $modified masks earlier declaration in same scope at /Users/ben/Sites/ClubTriumph/script/../lib/ClubTriumph/Schema/Result/Item.pm line 2042, <DATA> line 290.
"my" variable $c masks earlier declaration in same scope at /Users/ben/Sites/ClubTriumph/script/../lib/ClubTriumph/Schema/ResultSet/Entrant.pm line 27, <DATA> line 290.
"my" variable $password masks earlier declaration in same scope at /Users/ben/Sites/ClubTriumph/script/../lib/ClubTriumph/Schema/ResultSet/Entrant.pm line 32, <DATA> line 290.
"my" variable $username masks earlier declaration in same scope at /Users/ben/Sites/ClubTriumph/script/../lib/ClubTriumph/Schema/ResultSet/Entrant.pm line 33, <DATA> line 290.
Couldn't instantiate component "ClubTriumph::Model::ClubTriumphDB", "class (ClubTriumph::Model::ClubTriumphDB::Menu) must implement materialized_path_columns method! at /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/site_perl/5.28.0/DBIx/Class/MaterializedPath.pm line 19, <DATA> line 290."Compilation failed in require at /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/site_perl/5.28.0/Module/Runtime.pm line 314, <DATA> line 290. at /Users/ben/perl5/perlbrew/perls/perl-5.28.0/lib/site_perl/5.28.0/Catalyst/Test.pm line 155.
```

**No fix yet:**