#### Getting started ####

You need a UNIX-like system, with a recent PHP installation (5.3 or greater)

The simples
```
./lorg /path/to/access_log
```
better:
./lorg -u -h -g

#### Input formats ####

-i allowed input formats: nds_tmp common combined vhost logio cookie

#### Output formats ####

 -o allowed output formats: html map csv json xml sql cef raw

### Detect modes ###

## CHARS ##
 -d allowed detect modes: regex chars phpids mcshmm dnsbl geoip all
Currently, the following detection modes are implemented:

  einzelne algorihtmen dokumentieren!

### Attack vectors ###

 -a additional attack vectors: path argnames cookie agent all

### Client identfiers ###

 -c allowed client identfiers: host session user logname all

### Attack quantification ###

 -q allowed quantification types: status bytes replay all

### Threshold ###

 -t threshold level as value from 0 to n (default: 10)

### Verbosity level ###

 -v verbosity level as value from 0 to 3 (default: 1)

### Summerization ###

 -n do not summarize results, output single incidents

### URL-decoding ###

 -u urldecode encoded requests (affects reports only)

### DNS-lookups ###

 -h try to convert numerical addresses into hostnames

### DNSBL lookup ###

 -b allowed dnsbl types: tor proxy zombie spam dialup all
warum nicht tor-api statt dnsbl (weil KISS und server 90% statisch, erstmal low-priority)

### Geotargeting ###

 -g enable geotargeting (separate files are needed!)

### Tamper test ###

 -p perform a naive tamper detection test on logfile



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