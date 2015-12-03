In order to compile just the mig-agent do 
    
    make mig-agent

The nanosleep commit <https://github.com/tudalex/mig/commit/ef6da4a838648725f8e465ccc13276444f3beb0a>

###Oneliners###
* extracts all the syscalls for a "patched" mig-agent

        while (1); do cat ~/ping_test.json | sudo su root -c "strace ./mig-agent-latest -m ping -d 2>&1 >/dev/null" |sed -n -e '/nanosleep(/,$p' | grep -oP '^.*?\('|sort -u >> ~/syscalls10.txt; sleep 1; done;

* lists the syscalls

        watch -n1 "cat ~/syscalls10.txt| sort -u|sed 's/(//g'"


###Testing JSONs###
* ping

        {"class":"parameters","parameters":{"count":5,"destination":"google.com","destinationport":80,"protocol":"tcp","timeout":1}}
* file

        {"class":"parameters","parameters":{"searches":{"s1":{"paths":["/usr/bin"],"md5":["cf4eb543a119e87cb112785e2b62ccd0"]}}}}

* timedrift

        {"class":"parameters","parameters":{"drift": "5s"}}

* memory

        {"class":"parameters","parameters":{"searches":{"somesearchlabel":{"names":["firefox"],"contents": ["some bogus content"]},                     "another_search": {"libraries": ["libssl"],"bytes": ["afd37df8b18462"],"options": {"matchall": true, "maxlength": 50000}}}}}

* netstat

        {"class":"parameters","parameters":{"connectedip":["0.0.0.0/0"],"listeningport":["22"],"localip":["0.0.0.0/0"],"localmac":["^[0-9a-f]"],"neighborip":["0.0.0.0/0"],"neighbormac":["^[0-9a-f]"]}}


###Error response JSONs###

    {"foundanything":true,"success":false,"elements":null,"statistics":null,"errors":["runtime error: invalid memory address or nil pointer dereference"]}