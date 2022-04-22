```
#!/bin/bash
lxterminal -e "pi4j --run -Xmx2000M -Xms200M -XX:PermSize=256m -XX:MaxPermSize=512m -jar server.jar"
```
Whenever you first pull this repo, and any time you replace this file, please run the following command

`chmod +x start.sh`

If you don't know what this file does do not edit it please.
See the following documentation
https://docs.fileformat.com/programming/sh/