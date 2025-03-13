# Rendering issues

## Unable to determine GraphicsConfiguration

Some users may be unable to open the live simulation render. This can be caused by a known configuration issue for some Java versions with the JOGL library. The JOGL library is used for rendering. This issue can be recognized by the error message "Unable to determine GraphicsConfiguration" output in the terminal. The issue can be resolved by including the following Virtual Machine arguments (VM arg):

```
--add-exports java.base/java.lang=ALL-UNNAMED
--add-exports java.desktop/sun.awt=ALL-UNNAMED
--add-exports java.desktop/sun.java2d=ALL-UNNAMED
```