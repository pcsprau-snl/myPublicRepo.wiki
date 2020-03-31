Welcome to the myPublicRepo wiki!
### making directories all at one time

`mkdir -p test/{dir1,dir2,dir3}`

### find command
find files that have been modified in the last 24 hours,not owned by root, and do an ls -l on them
note: mtime: File's  data  was  last modified n*24 hours ago. 

`find / -mtime -1 ! -user root -exec ls -l {} \;`

### Turning system services on/off
`sudo systemctl start ssh`               Turn it on once

`sudo systemctl enable ssh`              Enable for all time

`sudo ss -antlp | grep sshd`            See if it is running. ss means socket statistics all, numeric, tcp, listening, process