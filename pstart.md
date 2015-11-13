```
#!/bin/bash
 NODE_ENV="development"
 OS="CentOS"
 jsfile=$1
 name=$2
 if [ -f "$jsfile" -a -n "$name" ];then
     pm2 start $1 --log-date-format "MM-DD HH:mm:ss" --name $2 --env $NODE_ENV --env $OS
 else
     # usage
     basename=`basename "$0"`
     echo "Usage: $basename <.js file's absolute path> <a name for pm2 list item to show>"
 fi
```