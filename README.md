# Linux Foundations

A personal Linux revision repository based on ten lessons, with command notes and a consolidated handbook. It is aimed at hands-on practice and cybersecurity foundations.

## Start here

- [Quick Revision Handbook](Networkchuck%20linux%20foundations/quick%20revision/Quick%20Revision%20Handbook.md)
- [Basic commands](Networkchuck%20linux%20foundations/video%201/basic%20commands.txt)
- [Files and navigation](Networkchuck%20linux%20foundations/video%202/files%20.txt)
- [Help and command discovery](Networkchuck%20linux%20foundations/video%203/help.txt)
- [User commands and permissions](Networkchuck%20linux%20foundations/video%204/user%20linux%20commands.txt)
- [Packages and tools](Networkchuck%20linux%20foundations/video%205/apt%2C%20dpkg%2C%20git%2C%20python%20pip.txt)
- [All lesson folders](Networkchuck%20linux%20foundations/)

## A small, safe terminal exercise

Run these commands as an ordinary user in your Linux VM. The exercise creates only a new temporary directory and never needs sudo.

```bash
lab=$(mktemp -d) || exit 1
cd "$lab" || exit 1
printf '%s\n' 'INFO session started' 'WARN failed login' > sample.log
pwd
ls -l
grep '^WARN' sample.log
chmod 600 sample.log
stat -c '%a %n' sample.log
```

Expected output from `grep` is `WARN failed login` and from GNU `stat` is `600 sample.log`. Explain what the permission bits mean and why keeping logs private can matter.

The file above is synthetic. After the exercise, return to your usual home directory; remove the temporary directory using your file manager when you no longer need it. Prefer a VM snapshot before experimenting with packages, services, permissions or networking. Do not change real system files or use elevated privileges without understanding the command first.

## Practice: count failed logins by account

This exercise uses a fictional event log, not your actual authentication logs. Run it in Bash in your VM. It creates a private temporary directory, requires no sudo and cleans up its own files.

```bash
(
  set -eu
  umask 077
  lab=$(mktemp -d)
  trap 'rm -f "$lab/auth-sample.log"; rmdir "$lab"' EXIT
  cat > "$lab/auth-sample.log" <<'EOF'
OK alice
FAIL bob
FAIL alice
FAIL bob
OK bob
EOF
  awk '$1 == "FAIL" && NF == 2 {print $2}' "$lab/auth-sample.log" |
    LC_ALL=C sort |
    uniq -c |
    awk '{print $2, $1}'
)
```

Expected output (`account count`):

```text
alice 1
bob 2
```

- `awk` selects well-formed failure records and extracts the account field.
- `sort` groups equal account names so `uniq -c` can count them.
- The last `awk` formats the account and count. A log with only `OK` records produces no rows.

Try adding another `FAIL alice` line before the closing `EOF` and predict the new count. This is a basic aggregation exercise, not a complete attack detector; a failed login can have an innocent explanation. In real investigations, log formats differ and counts require additional context.

Use the handbook to recall commands, practice in an isolated lab, and record what actually worked.
