# list all vm 
```
virsh list --all | awk '{print $2}'
```

# give info
```
virsh dominfo servername
```
awk '{SUM += $3} END { print SUM}'
