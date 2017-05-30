# Components
* jobber: 
    * client program
    * runs with caller's privileges
* jobberrunner:
    * per-user daemon that runs jobs
    * runs as a certain user
* jobbermaster: 
    * daemon that "owns" the jobberd process
    * runs as root

# Communication

Each jobberd process creates a Unix socket in the corresponding user's home directory, with default perms 0600.  A user can use the jobber program to send commands to its jobberd process, via this socket.

For commands that take the "-a" option (which applies them to all users), the jobber program tries to send the appropriate message to every jobberd process, succeeding or not depending on the calling user and the permissions of the various sockets.