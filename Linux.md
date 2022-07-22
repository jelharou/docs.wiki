[![](http://www.plantuml.com/plantuml/svg/PLDXQnH13Fq-loAWY1PgGSLF8gqzguZIud6Vf9JPdUnUT7Uo9DaxwwztPdEz2dwQD--zXEJjphbQ51iffp5EmSW6XA-KvzzmaGfBQXADE8Tmudm80tO6IWb3W1DOLGirSpLfWC9ynmIVey7pfoy25EB74vQOUxo5Aqm5me4TgDzQBuZv5Yuns_Lw4UxWOen_E2-zLjXGBB3YJJDdcmFyN_tkMTtY_HfbXr8CNgc_Z2S8uFTlb6rfUI7jDZWLyyyelB3hpVfZ25ARFkvsHGF2-buDnyLqrb26K_X0EGgXme5aDaS9TqLUuOvQXAuKg_DeRU4lENVKpvwd2riUiIYpea0YmTPOwA5geAPehr-TDcH7vkqR0B-Cc2WUOBRY77akvyIKJPtdoHnCmdM2eg3aE2XW3-qqK-xO3S9SMon77UeupRthwfjx5iS0NBDnSZ2h5Cyat4iS_zr_5wkmYXO3-2BSrtnlX5jKTLlHSUJi-0itMXqRHN567bBMn--HMSOuL7W70nKw0UKbxhCfgkwJImjcINfKTHiJxrrjjx57C8QMimaFnPHeHscEmx7IdRMqZaxvPS9EeMEfHHtvCYWZwV4LNEypoe8-2S-UqCtS3DHMS_rLgKLTC7UsZuBX77CwlCI_)](http://www.plantuml.com/plantuml/svg/PLDXQnH13Fq-loAWY1PgGSLF8gqzguZIud6Vf9JPdUnUT7Uo9DaxwwztPdEz2dwQD--zXEJjphbQ51iffp5EmSW6XA-KvzzmaGfBQXADE8Tmudm80tO6IWb3W1DOLGirSpLfWC9ynmIVey7pfoy25EB74vQOUxo5Aqm5me4TgDzQBuZv5Yuns_Lw4UxWOen_E2-zLjXGBB3YJJDdcmFyN_tkMTtY_HfbXr8CNgc_Z2S8uFTlb6rfUI7jDZWLyyyelB3hpVfZ25ARFkvsHGF2-buDnyLqrb26K_X0EGgXme5aDaS9TqLUuOvQXAuKg_DeRU4lENVKpvwd2riUiIYpea0YmTPOwA5geAPehr-TDcH7vkqR0B-Cc2WUOBRY77akvyIKJPtdoHnCmdM2eg3aE2XW3-qqK-xO3S9SMon77UeupRthwfjx5iS0NBDnSZ2h5Cyat4iS_zr_5wkmYXO3-2BSrtnlX5jKTLlHSUJi-0itMXqRHN567bBMn--HMSOuL7W70nKw0UKbxhCfgkwJImjcINfKTHiJxrrjjx57C8QMimaFnPHeHscEmx7IdRMqZaxvPS9EeMEfHHtvCYWZwV4LNEypoe8-2S-UqCtS3DHMS_rLgKLTC7UsZuBX77CwlCI_)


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

> cat /proc/[pid]/limits


## Update Packages
> sudo apt update

> sudo apt ugrade


## https://www.tecmint.com/disable-swap-partition-in-centos-ubuntu/
