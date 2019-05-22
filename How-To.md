# Github
* [[Move Github Wiki To Different Repository]]

# Docker
* Enter docker container shell
> sudo docker exec -it [name] bash

# Linux
* Find Largest files/directories
> du -Sh | sort -rh | head -5
* Increase max_conntrack 
  * > /sbin/sysctl -w net.netfilter.nf_conntrack_max=262144
  * > apt-get install conntrack
  * add `nf_conntrack` to `/etc/modules`


* Increase cpu frequency - increases power
  * > sudo apt-get install cpufrequtils
  
  * ```for i in `seq 0 31`; do  cpufreq-set -c $i -r -g performance; done```  where 31 is the index of the last cpu.  Use `grep -c ^processor /proc/cpuinfo` to get number of cpus.
* View process actual limits
  * ```cat /proc/<pid>/limits```

* https://www.tecmint.com/disable-swap-partition-in-centos-ubuntu/
