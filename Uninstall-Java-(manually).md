## Remove OpenJDK 19.0.2 (manually installed)
1. Check the location
```
/usr/libexec/java_home -V
```
Example:
```
/Users/zhamri/Library/Java/JavaVirtualMachines/openjdk-19.0.2
```

2. Delete JDK
```
rm -rf /Users/zhamri/Library/Java/JavaVirtualMachines/openjdk-19.0.2
```
If permission is denied, use sudo:
```
sudo rm -rf /Users/zhamri/Library/Java/JavaVirtualMachines/openjdk-19.0.2
```