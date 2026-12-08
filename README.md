# Always Online: Torrent trackers
![GitHub commit activity](https://img.shields.io/github/commit-activity/w/pradt2/always-online-torrent-trackers?style=for-the-badge)
![GitHub last commit](https://img.shields.io/github/last-commit/pradt2/always-online-torrent-trackers?style=for-the-badge)
![GitHub](https://img.shields.io/github/license/pradt2/always-online-torrent-trackers?style=for-the-badge)

A regularly checked list of public UDP BitTorrent trackers.

## How to use

- [udp_hosts.txt](https://raw.githubusercontent.com/pradt2/always-online-torrent-trackers/master/udp_hosts.txt): tracker URLs.
- [udp_ipv4s.txt](https://raw.githubusercontent.com/pradt2/always-online-torrent-trackers/master/udp_ipv4s.txt): IPv4 endpoints as `address:port`.
- [udp_ipv6s.txt](https://raw.githubusercontent.com/pradt2/always-online-torrent-trackers/master/udp_ipv6s.txt): IPv6 endpoints as `[address]:port`.

## FAQ

### But hard-coding of links is baaaad?!
Well, not exactly. Hard-coding of links which were never meant to be hard-coded is bad.
Here the situation is different. Since I recommend that users hard-code the links to the few specific files, I'll avoid doing anything that would make the link invalid (e.g. I won't change the name of the file, name of the repository, my Github username, etc.).

### But I still don't feel comfortable hard-coding any links...
Feel free to open an issue and let's discuss your specific needs.

### How often are the lists refreshed?
Checks are scheduled hourly. See the latest commit to a list for when it was last published.

### How are trackers checked?
The checker uses the UDP BitTorrent tracker protocol to connect and send an announce. It checks IPv4 and IPv6 endpoints, not HTTP or HTTPS trackers.

### I noticed that the lists are shuffled on each check. Why?
Lazy/inconsiderate devs will tend to just grab the top-most link from the list (and TBF, can we blame them?).
By shuffling the list, I ensure that we don't end up spamming the same host forever.

### What servers are checked, and how can I add more publicly available servers?
The list is in `candidates.txt`. Feel free to create a PR adding more servers, or just open an issue and list them there.

### My server is on your list, and I don't like it. What can I do?
Open an issue, and it will be removed from the automated checks within 24 hours.

