For Visual C++ you can enable compile time logging by setting /Bt+ under "Additional Options" for the project. And you can then extract the times use a command like this (using Windows Subsystem for Linux).

```shell
grep -e 'time(.*)=.*<.*>.*[.*]' build.log | sed -r 's/.*time.*\\([^\.]*).*< +[^0-9]*([0-9]+) +- +[^0-9]*([0-9]+) +> +*BB +\[(.*)\]/\1 \2 \3 \4/g' | awk '{ printf "%-10s %-10s %-15s %-15s %s\n", ($3 - $2)/10000000.0, ($1 == "c1xx") ? "FRONT-END" : "BACK-END", $2, $3, $4 }' | sort -n -k1 > compile.log
```
