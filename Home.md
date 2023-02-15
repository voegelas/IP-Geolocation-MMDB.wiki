# IP::Geolocation::MMDB

[![Workflow Status](https://github.com/voegelas/IP-Geolocation-MMDB/actions/workflows/linux.yml/badge.svg)](https://github.com/voegelas/IP-Geolocation-MMDB/actions)
[![AppVeyor Build Status](https://ci.appveyor.com/api/projects/status/github/voegelas/IP-Geolocation-MMDB)](https://ci.appveyor.com/project/voegelas/ip-geolocation-mmdb)

A Perl module that reads MaxMind DB files and maps IP addresses to location information such as country and city names. The module is a drop-in replacement for the deprecated MaxMind::DB::Reader module except for the Decoder class and the Moo features.

- [Documentation](https://metacpan.org/pod/IP::Geolocation::MMDB)
- [Mojolicious plugin](https://metacpan.org/pod/Mojolicious::Plugin::Geolocation::MMDB)
- [Exim and SpamAssassin integration](https://metacpan.org/pod/Mail::Exim::ACL::Geolocation)
- [Debian and RPM packages](https://build.opensuse.org/package/show/home:voegelas/perl-IP-Geolocation-MMDB)