# Possible Issues with the template

There might be an issue where the CPU usages gets quite high. It can be seen in `top`. This issue regards the process "rwserver". 

There is a few fixes to this:

1. One cause might be the fact that there exist other reports servers with the same same on the network. In that case, the report server must be renamed, and that should fix it.

2. Another cause can be that the namingservice are not started or have crashed. The solution to this issue is to simply start it again.