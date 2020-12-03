## How to resolve JVM incompatible error in eclipse

The JVM incompatible error can occur when multiple versions of JAVA are installed on your local machine. Locate your eclipse folder and open eclipse.ini.
Locate the line with -vmargs and insert the following before this line:

```
-vm
C:\Program Files\Java\jdk-15.0.1\bin\java.exe
```

where of course the second line should direct to your local java installment.