### **04. Bash Scripting (Q\&A)**

1. **Write a script to monitor disk usage and alert if usage exceeds 80%.**
   **Answer:**

   ```bash
   #!/bin/bash
   USAGE=$(df / | grep / | awk '{ print $5 }' | sed 's/%//g')
   if [ "$USAGE" -gt 80 ]; then
     echo "Disk usage is above 80%" | mail -s "Disk Alert" admin@example.com
   fi
   ```

2. **What is the difference between `$@` and `$*` in bash?**
   **Answer:** `$@` treats each quoted argument as a separate word; `$*` treats all arguments as a single string.

3. **Explain how to debug a Bash script.**
   **Answer:** Add `set -x` to trace command execution, or run script with `bash -x script.sh`.

4. **How to run a script only if a file exists?**
   **Answer:**

   ```bash
   [ -f /path/to/file ] && ./script.sh
   ```

5. **Write a script that reads a file line-by-line.**
   **Answer:**

   ```bash
   while read -r line; do
     echo "$line"
   done < filename.txt
   ```

6. **Explain the difference between `source script.sh` and `./script.sh`.**
   **Answer:** `source` runs the script in the current shell; `./script.sh` runs in a subshell.

7. **How to create and use a function in a script?**
   **Answer:**

   ```bash
   greet() {
     echo "Hello, $1!"
   }
   greet John
   ```

8. **What is exit status? How do you capture it?**
   **Answer:** It indicates command success/failure. Use `$?` to get the status of the last command.

9. **Script to archive logs older than 7 days.**
   **Answer:**

   ```bash
   find /var/log -name '*.log' -mtime +7 -exec tar -rvf old-logs.tar {} \; -exec rm {} \;
   ```

10. **Write a script to check if a service is running.**
    **Answer:**

```bash
if systemctl is-active nginx > /dev/null; then
  echo "Nginx is running"
else
  echo "Nginx is not running"
fi
```

11. **How to handle signals in bash?**
    **Answer:** Use `trap`:

```bash
trap "echo Caught SIGINT" SIGINT
```

12. **What is the use of `set -e` and `set -u`?**
    **Answer:** `set -e` exits script on error; `set -u` exits on unset variables.

13. **How do you pass arguments to a bash script?**
    **Answer:** `$1`, `$2`, etc. for positional args. Example: `./script.sh arg1 arg2`.

14. **Script to count number of users logged in.**
    **Answer:**

```bash
who | wc -l
```

15. **How to loop through a list of servers and SSH into them?**
    **Answer:**

```bash
for host in server1 server2; do
  ssh user@$host uptime
done
```

16. **What is a here document in bash?**
    **Answer:** A block of text used as input to commands:

```bash
cat <<EOF
Hello World
EOF
```

17. **Difference between `cron` and `at` in scripting.**
    **Answer:** `cron` schedules recurring tasks; `at` is for one-time scheduled jobs.

18. **How to use conditional expressions in bash?**
    **Answer:**

```bash
if [ $a -gt 10 ]; then
  echo "greater"
fi
```

19. **Script to compare two files and print differences.**
    **Answer:**

```bash
diff file1.txt file2.txt
```

20. **Explain the purpose of `/dev/null`.**
    **Answer:** A special file that discards output. Use `command > /dev/null 2>&1` to suppress output and errors.

21. **How to export variables from a script?**
    **Answer:** Use `export VAR=value`. To export for other scripts, `source` the script.

22. **How do you handle multi-line input in bash?**
    **Answer:** Use `read -r -d '' var` or `cat <<EOF` blocks.

23. **Script to find files modified in the last 24 hours.**
    **Answer:**

```bash
find . -type f -mtime -1
```

24. **How to validate user input in bash?**
    **Answer:**

```bash
read -p "Enter number: " num
[[ "$num" =~ ^[0-9]+$ ]] || echo "Invalid input"
```

25. **What is the shebang (`#!`) line? Why is it important?**
    **Answer:** Indicates the interpreter to be used. Example: `#!/bin/bash`. It's necessary for execution via `./script.sh`.

---

(Next: **05 – EC2** Q\&A with answers coming up)
