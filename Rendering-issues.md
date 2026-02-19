# Rendering issues

## Unable to determine GraphicsConfiguration

Some users may be unable to open the live simulation render. This can be caused by a known configuration issue for some Java versions with the JOGL library. The JOGL library is used for rendering. This issue can be recognized by the error message "Unable to determine GraphicsConfiguration" output in the terminal. The issue can be resolved by including the following Virtual Machine arguments (VM arg):

```
--add-exports java.base/java.lang=ALL-UNNAMED
--add-exports java.desktop/sun.awt=ALL-UNNAMED
--add-exports java.desktop/sun.java2d=ALL-UNNAMED
```

On windows you can pass these arguments through the command line. Alternatively, you can create a run.bat file in same folder as your iDynoMiCS jar file, this allows you to reuse the settings every time you run iDynoMiCS. Create run.bat file with the following content:

```
java --add-exports java.base/java.lang=ALL-UNNAMED --add-exports java.desktop/sun.awt=ALL-UNNAMED --add-exports java.desktop/sun.java2d=ALL-UNNAMED -jar iDynoMiCS-2.0.jar
pause
```

If you don't have your java instalment registered as windows environment variable you can run it by replacing the word ```java``` at the very start of script by the path to your java executable (for example ```"C:\jdk-25\bin\java.exe"```).