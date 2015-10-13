Oneliner that extracts all the syscalls for a "patched" mig-agent

    while (1); do cat ~/ping_test.json | sudo su root -c "strace ./mig-agent-latest -m ping -d 2>&1 >/dev/null" |sed -n -e '/nanosleep(/,$p' | grep -oP '^.*?\('|sort -u >> ~/syscalls10.txt; sleep 1; done;