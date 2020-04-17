## Find Largest files/directories
> du -Sh | sort -rh | head -5


## Increase max_conntrack
To allow more simultaneous connections

> /sbin/sysctl -w net.netfilter.nf_conntrack_max=262144

> apt-get install conntrack

add `nf_conntrack` to `/etc/modules`


## Increase cpu frequency
_This increases power consumption_

> sudo apt-get install cpufrequtils

Get the number of cpus
> grep -c processor /proc/cpuinfo

> ```for i in `seq 0 31`; do  cpufreq-set -c $i -r -g performance; done```

where 31 is number of cpus - 1


## View actual process limits

> cat /proc/<pid>/limits


## Update Packages
> sudo apt update

> sudo apt ugrade


## https://www.tecmint.com/disable-swap-partition-in-centos-ubuntu/
