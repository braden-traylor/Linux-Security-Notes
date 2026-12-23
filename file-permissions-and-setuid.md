# File Permissions and Setuid

Every file has three permission sets: owner, group, and other. Read is 4, write is 2, execute is 1, and each digit is the sum.

- `chmod 600` = owner can read/write, nobody else gets anything. Touched on this one before in regard to private keys.
- `chmod 644` = normal file. I can write it and everyone else can read it.
- `chmod 755` = programs and directories. Execute on a directory means I can enter it.
- `chmod 777` = everyone can do everything. Almost always a mistake, and a finding in security work.
- `ls -l` shows it as text: `-rw-------` is 600.

Setuid is a fourth digit in front, like `chmod 4755`. A setuid program runs as its owner instead of whoever launched it. That is how `passwd` and `sudo` work. The last Bandit level I completed (I believe 19-20) incorporated this concept. 

The risk: a setuid program that runs arbitrary commands or has a bug is a privilege escalation path. Real ones do one specific job, check authorization, and log. Auditing for them is a standard check: `find / -perm -4000`.
