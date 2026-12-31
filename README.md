# Awesome OpenBSD

*Curated list of resources about OpenBSD* :blowfish:

## Index

* [Official OpenBSD](#official-openbsd)
* [Projects around OpenBSD](#projects-around-openbsd)
* [OpenBSD Stats](#openbsd-stats)
* [OpenBSD-based projects](#openbsd-based-projects)
* [Hosting](#hosting)
* [Virtualization](#virtualization)
* [CI](#ci)
* [Community](#community)
  * [News](#news)
  * [Conferences](#conferences)
  * [BSD user groups](#bsd-user-groups)
  * [Mailing lists](#mailing-lists)
  * [Chats](#chats)
  * [X (Twitter)](#x-twitter)
  * [Mastodon](#mastodon)
  * [Interviews with OpenBSD developers](#interviews-with-openbsd-developers)
  * [Blogs](#blogs)
  * [OpenBSD communities by country](#openbsd-communities-by-country)
* [Selected articles](#selected-articles)
* [Videos](#videos)
* [Third-party repositories](#third-party-repositories)
* [OpenBSD Provisioning](#openbsd-provisioning)
* [Portable OpenBSD Components](#portable-openbsd-components)
* [OpenBSD Developers](#openbsd-developers)

## Official OpenBSD

* [OpenBSD Project](https://www.openbsd.org/)
* [OpenBSD Foundation](https://www.openbsdfoundation.org/)
* [OpenBSD FAQ](https://www.openbsd.org/faq/)
* [OpenBSD manual pages](https://man.openbsd.org/)
* [OpenBSD source code](https://cvsweb.openbsd.org/)
* [Download OpenBSD](https://www.openbsd.org/ftp.html) - mirrors and installation sets
* [Security advisories](https://www.openbsd.org/security.html), [errata](https://www.openbsd.org/errata.html), and [security fixes in -current](https://www.openbsd.org/plus.html)
* [OpenBSD Porter's Handbook](https://www.openbsd.org/faq/ports/)
* [Packages and ports FAQ](https://www.openbsd.org/faq/faq15.html)
* [Papers and presentations](https://www.openbsd.org/papers/)
* [Events](https://www.openbsd.org/events.html)
* OpenBSD Umbrella:
  * [OpenSSH](https://www.openssh.com/) - the premier connectivity tool for remote login with the SSH protocol
  * [LibreSSL](https://www.libressl.org/) - a version of the TLS/crypto stack forked from OpenSSL in 2014, with goals of modernizing the codebase, improving security, and applying best practice development processes
  * [OpenNTPD](https://www.openntpd.org/) - free and easy to use implementation of the Network Time Protocol
  * [OpenSMTPD](https://www.opensmtpd.org/) - free implementation of the server-side SMTP protocol as defined by RFC 5321
  * [OpenBGPD](https://www.openbgpd.org/) - free implementation of the Border Gateway Protocol, Version 4
  * [rpki-client](https://www.rpki-client.org/) - free and easy-to-use implementation of the RPKI for Relying Parties (RP) to facilitate validation of the Route Origin of a BGP announcement
  * [mandoc](https://mandoc.bsd.lv/) - free UNIX manpage compiler toolset
  * [Game of Trees](https://gameoftrees.org/) - version control system which prioritizes ease of use and simplicity over flexibility

## Projects around OpenBSD

* [OpenBSD Git mirrors](https://github.com/openbsd/) - OpenBSD CVS repository conversions for public consumption (managed by OpenBSD hackers)
* [OpenBSD Testing Infrastructure](http://bluhm.genua.de/) - infrastructure for semi-automatic testing of source code changes
* [OpenBSD Kernel fuzzer](https://syzkaller.appspot.com/openbsd) - kernel fuzzer, syzkaller, uses declarative description of syscall interfaces to manipulate programs (sequences of syscalls).
* [OpenBSD dmesg collection](https://dmesgd.nycbug.org/index.cgi?do=index&fts=OpenBSD) - user-submitted repository of OpenBSD dmesgs.
* [Hardware for OpenBSD](https://bsd-hardware.info/?d=OpenBSD) - anonymously collect hardware details of BSD-powered computers.
* [Unofficial OpenBSD Testing](https://github.com/ligurio/openbsd-tests/)
* [mdoc.su](http://mdoc.su/) - URL shortener for BSD manual pages
* [Status of OpenBSD mirrors](https://spacehopper.org/mirmon/top.html)
* [OpenBSD WIP](https://github.com/topics/openbsd-wip) - unofficial OpenBSD ports
* [OpenBSD Ports Readme](https://openports.pl/) - [maintained by @solene](https://dataswamp.org/~solene/2022-10-21-openports.pl.html)
* [OpenBSD.app package search](https://openbsd.app/) - maintained by [@qbit](https://codeberg.org/qbit/openbsd.app)
* [ports.to](https://ports.to/) - OpenBSD packages and ports search
* [SearchBSD](https://searchbsd.com/runs-on/openbsd) - directory of tools, apps and sites for OpenBSD and the other BSDs, filtered to OpenBSD
* [portroach](https://portroach.openbsd.org/) - OpenBSD Ports Distfile Scanner
* [Why OpenBSD rocks - The facts](https://why-openbsd.rocks/)
* [OpenBSD Howto](https://www.bsdhowto.ch/)
* [OpenBSD Router Guide](https://openbsdrouterguide.net/)

## OpenBSD Stats

* [OpenBSD stats](http://www.oxide.org/cvs) - CVS commit stats
* [OpenBSD releases EOL](https://endoflife.date/openbsd)

## OpenBSD-based projects

* `closed-source` [genua](https://www.genua.de/) offers sophisticated IT security solutions based on OpenBSD: The two-tier genugate system is the only firewall certified by the German Federal Office for Information Security (BSI) at E3 / high level under the ITSEC international standard.
* `closed-source` [Calyptix Security](https://www.calyptix.com/products/models/) - firewall to protect and manage SMB networks. See [slides](http://www.nycbsdcon.org/2010/presentations/lteo-nycbsdcon2010.pdf).
* `closed-source` [M:Tier](https://www.mtier.org/about-us/): OpenBSD thin client ([slides](http://www.mtier.org/assets/Uploads/latinoware-2013.pdf)), OpenBSD enterprise desktop for Fortune 500 companies ([slides](https://www.openbsd.org/papers/opencon07-gnome.pdf) and [article](https://undeadly.org/cgi?action=article&sid=20110420080633)), and [Long Term Support](https://www.mtier.org/).
* `opensource` [resflash](https://stable.rcesoftware.com/resflash/)
* `opensource` [FuguIta](https://fuguita.org/) is a live system based on OpenBSD that is designed to run from removable media. Note a portion of documentation is only available in Japanese.

## Hosting

* `vmm` [OpenBSD Amsterdam](https://openbsd.amsterdam/)
* `kvm` [RootBSD](https://www.rootbsd.net/)
* `kvm` [ARP Networks](https://www.arpnetworks.com/)
* `kvm` [RamNode](https://ramnode.com/)
* `kvm` [DigitalOcean](https://www.digitalocean.com) ([How-To](https://www.going-flying.com/blog/openbsd-on-digitalocean.html))
* `kvm` [Vultr](https://www.vultr.com/docs/setup-openbsd)
* `kvm` [Hetzner Cloud ARM64](https://www.blunix.com/blog/how-to-install-openbsd-on-hetzner-cloud-servers.html)
* `kvm` [BuyVM](https://buyvm.net/operating-systems/bsd-family/)
* `kvm` [Exoscale](https://exoscale.com/)
* `kvm` [BoxyBSD](https://boxybsd.com/)
* `kvm` [Linode](https://www.linode.com/) ([How-To](https://text.causal.agency/027-openbsd-linode.txt))
* `kvm` [Scaleway](https://www.scaleway.com/) ([How-To](https://poolp.org/posts/2026-10-31/openbsd-8.0-on-a-scaleway-instance/))
* `kvm` [Google Compute Engine](https://marc.info/?l=openbsd-misc&m=138757967321855&w=2)
* `kvm` [Data Center Light](https://datacenterlight.ch/)
* `kvm` [Tiny KVM](https://tinykvm.com/)
* `xen` [Amazon EC2](https://gist.github.com/reyk/b372af303eb86bab3fee#file-openbsd-amd64-20160809-aws)
* `xen` [AWS-OpenBSD](https://github.com/ajacoutot/aws-openbsd) - AWS playground for OpenBSD kids
* `xen` [TornadoVPS](https://tornadovps.com/) ([How-To Setup](https://tornadovps.com/documentation/openbsd), formerly prgmr.com)
* `hyper-v` [Azure DevOps](https://gist.github.com/reyk/f6d2c7b9567cae7b4270)
* `shell` [Devio.us](https://devio.us/)
* `shell` [Polarhome](http://www.polarhome.com/)
* `shell` [Free Shell Accounts](https://shells.red-pill.eu/)
* `shell` [tilde.institute](https://tilde.institute/) of OpenBSD Education

## Virtualization

* [Vagrant support](https://github.com/double-p/vagrant-openbsd)
* [Packer support](https://github.com/double-p/packer-builder-openbsd-vmm)

## CI

* [Cirrus CI](https://cirrus-ci.org/) - FreeBSD support, OpenBSD support in progress
* [Sourcehut](https://man.sr.ht/builds.sr.ht/compatibility.md#openbsd) - OpenBSD, FreeBSD and NetBSD support
* GitLab ([HowTo](https://frankgroeneveld.nl/2016/04/06/using-gitlab-ci-multi-runner-on-openbsd/))
* GitHub action [vmactions/openbsd-vm](https://github.com/vmactions/openbsd-vm)
* GitHub action [cross-platform-actions/action](https://github.com/cross-platform-actions/action) - OpenBSD, FreeBSD and NetBSD support
* [MinCI](https://github.com/kristapsdz/minci)

## Community

* [Quora](https://www.quora.com/topic/OpenBSD)
* [StackOverflow](https://stackoverflow.com/questions/tagged/openbsd)

### News

* [Undeadly](https://undeadly.org/) - OpenBSD Journal
* [OpenBSD Webzine](https://webzine.puffy.cafe/)
* [Lobsters OpenBSD tag](https://lobste.rs/t/openbsd)
* [Reddit /r/openbsd](https://reddit.com/r/openbsd/)

### Conferences

* [EuroBSDCon](https://eurobsdcon.org/)
* [AsiaBSDCon](https://asiabsdcon.org)
* [BSDCan](https://www.bsdcan.org/)
* [bhyvecon](https://bhyvecon.org/)
* [BSD devroom at FOSDEM](https://fosdem.org/)

### BSD user groups

* [Meetup BSD groups](https://www.meetup.com/topics/bsd/)
* [FreeBSD user groups](https://www.freebsd.org/usergroups.html)
* [OpenBSD user groups](https://www.openbsd.org/groups.html)
* [NetBSD user groups](https://www.netbsd.org/community/groups.html)

### Mailing lists

* [OpenBSD mailing lists](https://www.openbsd.org/mail.html)
* [MARC](https://marc.info/):
  * [openbsd-tech](https://marc.info/?l=openbsd-tech)
  * [openbsd-cvs](https://marc.info/?l=openbsd-cvs)
  * [openbsd-ports](https://marc.info/?l=openbsd-ports)
  * [openbsd-misc](https://marc.info/?l=openbsd-misc)

### Chats

* `irc` [#OpenBSD](https://web.libera.chat/?channels=#openbsd) on irc.libera.chat
* `matrix` [OpenBSD](https://matrix.to/#/%23openbsd%3Amatrix.org)
* `telegram` [OpenBSD Jumpstart](https://t.me/joinchat/EzTjLQuG8MdUSVqFS1xA4w)
* `telegram` [OpenBSD English](https://t.me/openbsd_en)
* `telegram` [OpenBSD Russian](https://t.me/openbsd_ru)
* `telegram` [OpenBSD Chinese](https://t.me/openbsd_zh)
* `telegram` [OpenBSD Brazil](https://t.me/OpenBSDbr)
* `telegram` [OpenBSD Spain](https://t.me/OpenBSD_es)
* `telegram` [BSDar Argentina](https://t.me/BSDar)

### X (Twitter)

* [@OpenBSD](https://twitter.com/OpenBSD)
* [OpenBSD Commits To Twitter](https://github.com/afresh1/openbsd-commits-to-twitter) (maintained by [Andrew Fresh](https://twitter.com/afresh1))
* [@OpenBSDJournal](https://twitter.com/openbsdjournal) - tweets to Undeadly.org stories
* [@OpenSMTPD](https://twitter.com/opensmtpd)
* [@OpenBSDNow](https://twitter.com/openbsdnow) - OpenBSD News & Updates
* [@mpotd_openbsd](https://twitter.com/mpotd_openbsd) - Man Page of The Day

### Mastodon

* [OpenBSD Commits To Mastodon](https://github.com/danieljakots/openbsd-commits-to-mastodon)
* [bsd.network](https://bsd.network/)
* [@phessler](https://bsd.network/@phessler) - bsd.network's admin
* [@AFresh1](https://bsd.network/@AFresh1)
* [@bcallah](https://bsd.network/@bcallah)
* [@akpoff](https://bsd.network/@akpoff)
* [@brynet](https://bsd.network/@brynet)
* [@h3artbl33d](https://bsd.network/@h3artbl33d)
* [@OpenBSDAms](https://bsd.network/@OpenBSDAms)
* [@openbsdnow](https://bsd.network/@openbsdnow)
* [@polishdub](https://bsd.network/@polishdub)

### Interviews with OpenBSD developers

* Bryan Steele (brynet@) [beastie.pl](https://web.archive.org/web/20160328131143/http://beastie.pl/deweloperzy-openbsd-bryan-steele/)
* Theo de Raadt [Yandex](https://events.yandex.ru/lib/talks/1487/), [Linux.com](https://www.linux.com/news/interview-theo-de-raadt-openbsd), [KernelTrap](https://web.archive.org/web/20060421165150/http://kerneltrap.org/node/6)
* Alexander Yurchenko [eax.me](https://eax.me/eaxcast-s02e01/)
* David Gwynne [bsdtalk](https://bsdtalk.blogspot.ru/2006/05/bsdtalk046-interview-with-openbsd.html)
* Stefan Sperling [distrowatch](https://distrowatch.com/weekly.php?issue=20100517#feature)
* Bob Beck [bsdtalk](https://bsdtalk.blogspot.ru/2006/09/bsdtalk068-interview-with-openbsd.html)
* Marco Peereboom [bsdtalk](https://archive.org/details/bsdtalk027)
* Daniel Hartmeier [onlamp](https://web.archive.org/web/20090108231624/http://www.onlamp.com/pub/a/bsd/2004/04/15/pf_developers.html)
* Joris Vink [bsdtalk](https://archive.org/details/bsdtalk050)
* Robert Nagy [The Document Foundation](https://blog.documentfoundation.org/blog/2011/01/21/developer-interview-robert-nagy/)
* Joshua Stein [The Setup](https://usesthis.com/interviews/joshua.stein/), [beastie.pl](https://web.archive.org/web/20160304043723/http://beastie.pl/deweloperzy-openbsd-joshua-stein/)
* Marc Espie [linuxfr.org](https://linuxfr.org/news/entretien-avec-des-d%C3%A9veloppeurs-francophones-dopenbsd-partie-1), [beastie.pl](https://web.archive.org/web/20160404154248/http://beastie.pl/deweloperzy-openbsd-marc-espie/)
* Gilles Chehade [bronevichok.ru](https://bronevichok.ru/blog/2014/07/29/testing-of-opensmtpd.html), [beastie.pl](https://web.archive.org/web/20160304040101/http://beastie.pl/deweloperzy-openbsd-gilles-chehade/)
* Henning Brauer [IOException.de](http://tmp.marmaro.de/www.ioexception.de/2013/10/16/interview-henning-brauer/index.html), [beastie.pl](https://web.archive.org/web/20160304040842/http://beastie.pl/deweloperzy-openbsd-henning-brauer/)
* Mike Larkin [bsdtalk](https://bsdtalk.blogspot.ru/2010/08/bsdtalk195-mike-larkin.html)
* Anil Madhavapeddy [FOSDEM](https://archive.fosdem.org/2012/interview/anil-madhavapeddy.html)
* Pierre-Yves Ritschard [bsdtalk](http://bsdtalk.blogspot.ru/2007/02/bsdtalk097-openbsd-developer-pierre.html)
* Claudio Jeker [bsdtalk](https://bsdtalk.blogspot.ru/2007/01/bsdtalk095-openbsd-developer-claudio.html)
* Jason Wright [bsdtalk](https://bsdtalk.blogspot.ru/2006/11/bsdtalk082-openbsd-developer-jason.html)
* Marc Balmer [bsdtalk](https://bsdtalk.blogspot.ru/2006/10/bsdtalk076-openbsd-developer-marc.html)
* Matthieu Herrb [bsdtalk](http://bsdtalk.blogspot.ru/2007/04/bsdtalk106-interview-with-matthieu.html), [bronevichok.ru](https://bronevichok.ru/blog/2014/08/06/testing-of-xorg.html)
* Ingo Schwarze (schwarze@) [beastie.pl](https://web.archive.org/web/20160404205317/http://beastie.pl/deweloperzy-openbsd-ingo-schwarze/)
* Vadim Zhukov (zhuk@) [beastie.pl](https://web.archive.org/web/20160304045614/http://beastie.pl/deweloperzy-openbsd-vadim-zhukov/)
* Dmitrij Czarkoff (czarkoff@) [beastie.pl](https://web.archive.org/web/20160304041801/http://beastie.pl/deweloperzy-openbsd-dmitrij-d-czarkoff/)
* Landry Breuil (landry@) [beastie.pl](https://web.archive.org/web/20160304044831/http://beastie.pl/deweloperzy-openbsd-landry-breuil/)
* Ted Unangst (tedu@) [beastie.pl](https://web.archive.org/web/20160304045544/http://beastie.pl/deweloperzy-openbsd-ted-unangst/), [Lobsters](https://lobste.rs/s/ppopah/lobsters_interview_with_ted_unangst)
* Brandon Mercer (bmercer@) [beastie.pl](https://web.archive.org/web/20160304051407/http://beastie.pl/deweloperzy-openbsd-brandon-mercer/)
* Antoine Jacoutot (ajacoutot@) [beastie.pl](https://web.archive.org/web/20160304052709/http://beastie.pl/deweloperzy-openbsd-antoine-jacoutot/)
* Stefan Sperling (stsp@) [beastie.pl](https://web.archive.org/web/20160304044753/http://beastie.pl/deweloperzy-openbsd-stefan-sperling/)

### Blogs

* [Peter Hansteen's blog](https://bsdly.blogspot.com/) - OpenBSD and BSD advocacy
* [Solene's blog](https://dataswamp.org/~solene/) - OpenBSD tutorials and notes
* [jcs@'s blog](https://jcs.org/) - OpenBSD development notes
* [Eric Radman's blog](https://eradman.com/posts/) - OpenBSD articles and screencasts
* [x61.sh](https://x61.sh/log/) - OpenBSD how-tos
* [Tumfatig's blog](https://www.tumfatig.net/) - BSD and OpenBSD notes

### OpenBSD communities by country

* [OpenBSD Brazil](https://openbsd-br.org)
* [OpenBSD Pour Tous (France)](https://openbsd.fr.eu.org/)

## Selected articles

* [Keeping Your OpenBSD System In Trim: A Works For Me Guide](https://bsdly.blogspot.com/2012/07/keeping-your-openbsd-system-in-trim.html)
* [OpenBSD Workstation Guide](https://web.archive.org/web/20190223233854/https://begriffs.com/posts/2017-05-17-openbsd-workstation-guide.html)
* [OpenBSD on a Laptop](https://www.c0ffee.net/blog/openbsd-on-a-laptop/)
* [Installing OpenBSD on your laptop is really hard (not)](http://www.k58.uk/openbsd.html)
* [OpenBSD: why and how](https://sivers.org/openbsd)
* [Configuring SNMP v3 on OpenBSD 6.4](https://thefreecountry.wordpress.com/2018/11/27/configuring-snmp-v3-on-openbsd-6-4/)
* [An OpenBSD Workstation](https://eradman.com/posts/openbsd-workstation.html)
* [Enlightenment on OpenBSD](https://web.archive.org/web/20181227182939/http://enform.haxlab.org/)
* [An awesome OpenBSD 6.1 desktop](https://github.com/WyldePointer/openbsd-desktop) (XFCE)
* [OpenBSD Gaming Resource](https://web.archive.org/web/20180217023211/https://mrsatterly.com/openbsd_games.html)
* [Screencasting with OpenBSD](https://eradman.com/posts/screencasting.html)
* [OpenBSD's Autoinstall](https://eradman.com/posts/autoinstall-openbsd.html)
* [Getting OpenBSD running on Raspberry Pi 3](https://undeadly.org/cgi?action=article&sid=20170409123528)
* [OpenBSD manpages reading list](https://gist.github.com/QWxleA/0a3e28f4a3387e5087e8f3608c32fd03)
* [OpenBSD porting workshop, August 11, 2018](https://www.twitch.tv/videos/296003844) - twitch.tv video by bcallah@
* [Debian on OpenBSD vmd (without qemu or another debian system)](https://www.netzbasis.de/openbsd/vmd-debian/)
* [Nextcloud with OpenBSD](https://docs.nextcloud.com/server/latest/admin_manual/installation/example_openbsd.html)
* [Dendrite (Matrix server) with OpenBSD](https://x61.sh/log/2022/10/20221021T153746-dendrite.html)
* [Backups with Bupstash on OpenBSD](https://x61.sh/log/2022/01/20220117T191751-backups.html)
* [Wireguard on OpenBSD](https://x61.sh/log/2022/01/20220104T122904-wireguard.html)
* [GoT on OpenBSD](https://x61.sh/log/2022/01/20220127T190458-got.html)
* [K3s cluster over vmm on OpenBSD](https://x61.sh/log/2022/09/20220926T143151-openbsd_alpine_k3s_cluster.html)
* [Rspamd dashboard with Relayd](https://x61.sh/log/2022/10/20221027T115439-rspamd-dashboard.html)

## Videos

* [An Introduction to OpenBSD](https://www.youtube.com/watch?v=EkDVKthufAM)
* [OpenBSD talks, interviews and guides](https://www.youtube.com/playlist?list=PLbET-7keUM8qdq16cDrx-dw2SVXBLH4hk)
* [The OpenBSD guy channel](https://www.youtube.com/@TheOpenBSDguy)
* [BSD Now](https://www.bsdnow.tv/) - weekly BSD podcast and video

## Third-party repositories

* [OpenBSD wallpapers](https://github.com/raffaelschneider/openbsd-wallpapers/)
* [Scripts to run an OpenBSD mirror](https://github.com/bluhm/mirror-openbsd)
* [snap, an OpenBSD upgrade tool](https://codeberg.org/qbit/snap)
* [upobsd](https://github.com/semarie/upobsd) - download, verify and patch bsd.rd image
* [dyndnsd](https://github.com/mario-campos/dyndnsd) - Dynamic DNS Daemon for OpenBSD
* [OpenMDNS](https://github.com/haesbaert/mdnsd) - [Mdns daemon for OpenBSD](http://www.haesbaert.org/openmdns/)
* [awesome pledge(2)](https://github.com/PeterTonoli/awesome-pledge)
* [A collection of awesome BSD related stuff](https://github.com/DiscoverBSD/awesome-bsd)
* [OpenBSD JumpStart](https://www.openbsdjumpstart.org/) - Learn to tame OpenBSD quickly
* [OpenBSD and you](https://home.nuug.no/~peter/openbsd_and_you/) - How to have fun with the world’s most important free software project (by Peter Hansteen)
* [PF and Networking Tutorial](https://home.nuug.no/~peter/pftutorial/) - on BSDCan 2018 by Peter Hansteen and Massimiliano Stucchi
* [OpenBSD Daily](https://blog.tintagel.pl/2017/06/09/openbsd-daily.html) - [mulander/openbsd-daily](https://github.com/mulander/openbsd-daily): readings by mulander and duncaen

## OpenBSD Provisioning

* [openbsd-cookbooks](https://github.com/ligurio/openbsd-cookbooks)
* [ansible-role-mailserver](https://git.sr.ht/~gonzalo/ansible-role-mailserver)
* [vmm_setup](https://git.sr.ht/~gonzalo/vmm_setup)
* [homebrew-openbsd-pcengines-router](https://github.com/martinbaillie/homebrew-openbsd-pcengines-router/)
* [northox/openbsd-apu2](https://github.com/northox/openbsd-apu2)
* [elad/openbsd-apu2](https://github.com/elad/openbsd-apu2)
* [openbsd-on-erl](https://github.com/codeghar/openbsd-on-erl)
* [vedetta](https://github.com/vedetta-com/vedetta) - OpenBSD Router Boilerplate
* [caesonia](https://github.com/vedetta-com/caesonia) - OpenBSD Email Service (there's also a [Playbook for Caesonia](https://github.com/vedetta-com/ansible-role-caesonia))
* [fvwm-config-on-openbsd](https://github.com/bfmartin/fvwm-config-on-openbsd) - Configuration files for the FVWM window manager on a modern OpenBSD
* [ohmyksh](https://codeberg.org/qbit/ohmyksh) - A framework for OpenBSD's ksh
* [openbsd.run](https://openbsd.run/) - An OpenBSD-focused Ansible playbook embedded in type-annotated Python
* [ksh-got-prompt](https://github.com/bfmartin/ksh-got-prompt) - Show the Status of a GOT Repository in a KSH Prompt

## Portable OpenBSD Components

* [OpenSMTPD](https://github.com/opensmtpd)
* [OpenIKED](https://github.com/reyk/openiked)
* [LibreSSL](https://github.com/libressl-portable/portable)
* [cwm(1)](https://github.com/chneukirchen/cwm) - portable version of OpenBSD's cwm(1) window manager
* [doas](https://github.com/Duncaen/OpenDoas)
* ksh(1): [ibara/oksh](https://github.com/ibara/oksh), [dimkr/ksh](https://github.com/dimkr/loksh)
* [file(1)](https://github.com/brynet/file)

## OpenBSD Developers

* [@fcambus](https://github.com/fcambus)
* [@mbelop](https://github.com/mbelop)
* [@omoerbeek](https://github.com/omoerbeek)
* [jcs@](https://github.com/jcs)
* [djm@](https://github.com/djmdjm)
* [bluhm@](https://github.com/bluhm)
* [@pirofti](https://github.com/pirofti)
* [@kristapsdz](https://github.com/kristapsdz)
* [@semarie](https://github.com/semarie)
* [@jasperla](https://github.com/jasperla)
* [@ajacoutot](https://github.com/ajacoutot)
* [@bob-beck](https://github.com/bob-beck)
* [@afresh1](https://github.com/afresh1)
* [@yasuoka](https://github.com/yasuoka)
* [@reyk](https://github.com/reyk)
* [@shadchin](https://github.com/shadchin)
* [@vext01](https://github.com/vext01)
* [@tedu](https://github.com/tedu)
* [@grayed](https://github.com/grayed)
* [@nicm](https://github.com/nicm)
* [@mfriedl](https://github.com/mfriedl)
* [@hallexander](https://github.com/hallexander)
* [@ratchov](https://github.com/ratchov)
* [@ischwarze](https://github.com/ischwarze)
* [@qbit](https://github.com/qbit)
* [@cjeker](https://github.com/cjeker)
* [@rnagy](https://github.com/rnagy)
* [@millert](https://github.com/millert)
* [@poolpOrg](https://github.com/poolpOrg)
* [@busterb](https://github.com/busterb)
* [@marcespie](https://github.com/marcespie)
* [@bsdkurt](https://github.com/bsdkurt)
* [@bentley](https://github.com/bentley)

----
Please [donate](https://www.openbsd.org/donations.html) to the OpenBSD project.
