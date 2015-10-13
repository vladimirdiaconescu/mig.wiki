#Oneliners#
* extracts all the syscalls for a "patched" mig-agent

        while (1); do cat ~/ping_test.json | sudo su root -c "strace ./mig-agent-latest -m ping -d 2>&1 >/dev/null" |sed -n -e '/nanosleep(/,$p' | grep -oP '^.*?\('|sort -u >> ~/syscalls10.txt; sleep 1; done;

* lists the syscalls

        watch -n1 "cat ~/syscalls10.txt| sort -u|sed 's/(//g'"


In order to compile just the mig-agent do 
    
    make mig-agent