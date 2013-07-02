## Requirements

LORG requires a recent PHP installation (5.3 or greater) within an UNIX-like system (Linux, xBSD).

## Getting started

For the most simple usage, and logfile format auto-detection try:
```
./lorg /path/to/access_log
```
Since this will probably not meet your requirements, LORG is highly cusomizable. A good default usage with robust PHPIDS attack detection, quantificationn based on 'bytes-sent' outliers, DNSBL and hostname lookups, geotargeting and url-decoding might be somthing like:
```
./lorg -d phpids -b all -q bytes -u -g -h /path/to/access_log
```

### Input formats

```-i allowed input formats: nds_tmp common combined vhost logio cookie```

The input logfile format can be set with the `-i` parameter. Currently supported formats are shown below:

* `common`:  NCSA Common Log Format (CLF) (`%h %l %u %t \"%r\" %>s %b`))
* `combined`: common + referer + user agent (`%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"`)
* `vhost`: combined + canonical server name (`%v %h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"`)
* `logio`: comined + mod_logio bytes-sent/recv (`%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\ %I %O"`)
* `cookie`: combined + contents of cookie (`%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\" \"%{Cookie}i\"`)

Additional, custom formats can be easily defined in Apache [mod_log_config](http://httpd.apache.org/docs/current/mod/mod_log_config.html) syntax in [$allowed_input_types](https://github.com/jensvoid/lorg/blob/master/lorg#L31).
If no input logfile format is given, LORG will try to 'guess' the format by matching against corresponding regular expressions.

### Output formats

```-o allowed output formats: html json xml csv```

The output format for reports can be set with the `-o` parameter. Currently supported formats are shown below:

* `html`: HTML-file, report is realized as HTML table (with additional information, if [summerization](#summerization) is enabled)
* `json`: JSON-file, can be read by the SIMILE exhibit widget, if saved as `simile/exhibit/*/results.xml` (see simile/README.TXT)
* `xml`: XML-file, can be read by the SIMILE timeline widget, if saved as `simile/timeline/results.xml` (see simile/README.TXT)
* `csv`: CSV file, sparated by `;` with `"` as text delimiter; can be process by spreadsheet programm like Gnumeric or LibreOffice Calc 

If no output format is given, `html` will be used.

### Detect modes ###

```-d allowed detect modes: chars phpids mcshmm dnsbl geoip all```

The attack detection mode can be set with the `-o` parameter. Currently supported formats are shown below:

Currently, the following detection modes are implemented:

#### CHARS ####

use case:

#### PHPIDS ####

use case:

#### MCSHMM ####

use case:

#### GEOIP ####

use case:

#### DNSBL ####

use case:

### Attack vectors ###

```-a additional attack vectors: path argnames cookie agent all```

By default, LORG only scans URL Query string values for attacks. This is due to performance reasons and limiting the number of false positives. However, additional attack vectors can be defined with the `-a` parameter. Currently supported vectors are shown below:

* `path`: URL query path (`*/a.php*?b=c`)
* `argnames`: URL query string field ()
* `cookie`: content of cookies, if available
* `agent`: user agent string, if available
* `all`: check all

### Client identfiers ###

```-c allowed client identfiers: host session user logname all```

### Attack quantification ###

```-q allowed quantification types: status bytes replay all```

### Threshold ###

```-t threshold level as value from 0 to n (default: 10)```

### Verbosity level ###

```-v verbosity level as value from 0 to 3 (default: 1)```

### Summerization ###

```-n do not summarize results, output single incidents```

### URL-decoding ###

```-u urldecode encoded requests (affects reports only)```

### DNS lookups ###

```-h try to convert numerical addresses into hostnames```

### DNSBL lookups ###

```-b allowed dnsbl types: tor proxy zombie spam dialup all```
warum nicht tor-api statt dnsbl (weil KISS und server 90% statisch, erstmal low-priority)

Apart from collecting basic data from the log file, we can also ‘create’ new informa-
tion out of it. One way to enrich given web log data is to add DNSBL lookup query
results. An attacker might try to hide his identity behind open proxies, botnets or
other kinds of middleman nodes. Noticing this kind of obfuscation is important – for
instance if legal action is taken into consideration. It should, however, be avoided to
mistakenly blame the operator of an anonymizing service.
The concept of providing Real-time Blackhole List (RBL) was invented by militant
anti-spam activist Paul Vixie back in 1997 and later combined with the Domain Name
System by Eric Ziegast. DNS-based blackhole lists (DNSBL) as documented in
[Lev10] offer a way to detect whether an IP address has already been ‘conspicuous’
in the past, e.g. as a source of spam. The concept is simple: A DNS request for the
questionable IP address is made to a DNSBL provider – if it resolves (A-record), the
address is blacklisted there. Unfortunately, this method has its flaws: neither is any
DNSBL service in existence which hosts a complete list of ‘offending’ IP addresses,
nor does a listed address definitely fall within the scope of this offense.
The effectiveness of DNSBLs in terms of accuracy is discussed in [JS04] and
[RFD06]. They conclude that there is a wide variation in coverage and false positive
rate of each blacklist.
Although DNSBL was originally introduced to identify e-mail spammers, there are
blackhole lists for various purposes nowadays. For example, one can ask the list
tor.dnsbl.sectoor.de whether a client is routed through a node of the Tor
anonymizing network4 . Similar lists exist for open proxies (HTTP, SOCKS, etc.) or
remote-controlled, trojan horse infected computers (so-called ‘zombies’ often acting
as part of a botnet). For forensics, it may also be interesting to see if an attack comes
from a dial-up line, as commonly used by private individuals. Table 2.1 gives an
overview of used DNSBL types and servers.

  'tor'    => array('tor.dnsbl.sectoor.de'),
  'proxy'  => array('dnsbl.proxybl.org', 'http.dnsbl.sorbs.net', 'socks.dnsbl.sorbs.net'),
  'zombie' => array('xbl.spamhaus.org', 'zombie.dnsbl.sorbs.net'),
  'spam'   => array('b.barracudacentral.org', 'spam.dnsbl.sorbs.net', 'sbl.spamhaus.org'), # 'sbl.nszones.com': slow!
  'dialup' => array('dyn.nszones.com'), # slow!
  'all'    => ''
Table 2.1.: DNS blackhole list types and servers
In our implementation, the type of DNSBL can be chosen by setting the parameter -b.
To speed up requests, we make use of a local cache for both DNS and DNSBL lookups.
A trivial DNSBL-based method for outlier detection is described in Section 3.4.



### Geotargeting ###

```-g enable geotargeting (separate files are needed!)```

Another feature to enrich given web log data is to add GeoIP information. This makes
sense for two reasons: first, the geographical origin of requests alone is interesting for
forensic analysis. Second, by comparing the miscellaneous clients’ geolocations we
can find potential outliers, as described in Section 3.5.
Using reverse DNS lookups, we are able to convert an IP address into a hostname.
This is helpful sometimes, but usually gives only a vague insight on the whereabouts
of the client machine. With geotargeting techniques however, it is possible to track a
client on a physical (geographical) level instead of a logical (network) level.
[DVGD96] propose to add an experimental DNS RR type which allows DNS servers
to carry location information about hosts, networks and subnets but it relies on the
participation of DNS server operators and has not been adopted so far. Therefore, two
major approaches have evolved for IP-based geotargeting: active and passive methods.
Active methods include network delay measurements and comparison to reference
hosts [PS01], constraint-based geolocation (CBG) [GZCF04], topology-based geolo-
cation (TBG) [KBJK+ 06] and the use of external information like demographics data
[WSS07] or geographical locations derived through web mining [WBF+ 11].
Passive methods make use of a database of net blocks and their corresponding geolo-
cation. They disclose the relationship between the geolocation (country, region/state,
city) of a subnet owner (e.g. university, ISP) and its allocated IP address space.


While active methods are considered more accurate, obtaining GeoIP data from a
‘demographics provider’ is generally faster and more practicable for our intent to
geolocate up to thousands of addresses. Therefore we have not implemented our own
geotargeting technique but query an existing database. Several commercial GeoIP
databases with different levels of completeness and accuracy exist as examined in
[SZ11] and [PUK+ 11]. To integrate geotargeting into our program, we make use of
the publicly available database ‘GeoLite City’ by Maxmind5 .
Thus we are able to generate a new data record ‘geolocation’ based on the IP address
of a client. A GeoIP-based method for outlier detection is described in Section 3.5.
In our implementation, the parameter -g enables geotargeting.



### Tamper test ###

```-p perform a naive tamper detection test on logfile```

After breaking into a computer system, the attacker will likely try to scrub the log files to cover her tracks. However, non-tampered log data is necessary for any post-attack forensics. Therefore a simple anomaly check against the input logfile, which may at least detect rough tamper, can be run using the `-p` parameter. It can identify a ‘loss’ of data within the logfile by searching for overly long time slots with no activity at all. This is done by a one-sided Grubbs’ outlier test on the logfile's inter-request time delays. Keep in mind that outliers can be caused by normal phenomena (temporarily disabled log services, network downtimes, clock changes, no company access at Christmas etc.), which is why this naive ‘completeness test’ is error-prone. Also, it will only detect large-scale truncations within the log data.

### Input file ###

The name of the input logfile to parse. This argument MUST be given.

### Output file ###

An output file name for the report generated by LORG can be given as the very last argument. It SHOULD have a file extension corresponding to the output file format (e.g. `html`). If no output file name is given, a file named `report_date.format` will be written within the current working directory.

### FAQ

**Q:** _What does LORG stand for?_  
**A:** Emm... 'Logfile Outlier Recognition and Gathering'. Also it is an old Irish word ([ˈl̪ˠɔɾˠə]) for trace, track, trail.

**Q:** _Why would anyone call a programm LORG?_  
**A:** Unfortunately all the other cool names had already been taken.

**Q:** _What is LORG all about?_  
**A:** It's a PHP-CLI programm that implements various detection techniques to automatically scan your HTTPD logfiles for attacks against web applications.

**Q:** _A CLI programm? Why in hell use PHP?_  
**A:** At the beginning it seemed a good idea, because PHPIDS could be easily integrated. Then things got bigger than expected...

**Q:** _What logfile formats are supported?_  
**A:** Out of the box, common, combined (Apache, nginx) and some other formats are supported. All [mod_log_config](http://httpd.apache.org/docs/current/mod/mod_log_config.html)-compatible formats like `'custom' => '%h %l %u %t \"%r\" %>s %b %{X-Forwarded-For}'` will do, if defined in `$allowed_input_types` in the code.

**Q:** _What about W3C-extended (IIS) log file formats?_  
**A:** Convert, using e.g. [rconvlog](http://rebex.net/rconvlog/)

**Q:** _Shouldn't we have a look at Apache's error_log files, in addition to access_logs?_  
**A:** From a forenscis perspective: absolutely! At the moment, automated parsing and interpretation of error_log files is not implemented, however this might become a feauture in the future.

**Q:** _How do i can various separate logfiles at once?_  
**A:** Merge, using e.g. [logmerge](http://code.google.com/p/logmerge). If you have several access.log.*.gz files, try something like `gunzip access.log.*.gz && cat access.log.* > merged.log`.

**Q:** _How to whitelist/exclude certain noisy clients (e.g. legimimate pentesting security scanners) from detection?_  
**A:** `grep -v` is your friend.

**Q:** _Why does the urldecode switch (`-u`) have no effect on detection results?_  
**A:** The `-u` switch only affects visualization (= output file). For detection, all HTTP requests are automatically url-decoded before processing.

**Q:** _Is it possible to output *all* incidents, including harmless ones?_  
**A:** Yes. Use `-t 0`.

**Q:** _How fast is LORG?_  
**A:** LORG's performance is primarily dependend on the selected detect mode (`-d`). While the 'chars' mode performs acceptable (about 50.000 loglines per minute), advanced learning algorithms like 'mcshmm' will take much longer (while beeing more accurate). To speed up processing, try to set `$only_check_webapps = true` in the code and do not use any additional attack vectors (`-a`) or DNS/DNSBL (`-h`, `-b`) lookups, as they can be performance killers.

**Q:** _How much memory does LORG require?_  
**A:** LORG was written with low memory in mind. Depending on the selected detection modes it might still require up to the size of the processed logfile in the worst case. If summarization is disabled (`-n`), LORG should not require more than 4MB of memory as all loglines are parsed, analyzed and directly written to the output file without caching.

**Q:** _Will it work on Windows?_  
**A:** No.

### KNOWN ISSUES

* To make the PHPIDS detection mode work, a symlink `IDS -> .` needs to be created in the `phpids/` folder
* Geotargeting is incompatible with the `php5-geoip` Debian/Ubuntu package
* When showing the results within an SIMILE Exhibit map, your web browser might hang if several thousand or more results are to be displayed
* And many, many more...
