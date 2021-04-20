There are several common gotchas in building the imported BB10 app projects in Momentics:

1. `src/` directory is not added to the sources list. Which results in the files missing from `config.pri`, and a `qcc` error when it tries to build an empty sources list. To fix, right click the `src/` folder, follow into Properties - C/C++ source, and add the directory.

2. `<Qt/Qimage.h>` missing error or similar. If your project is on case sensitive filesystem (e.g. ext4fs on GNU/Linux) then you need to find the name of the source file and most commonly just lowercase it, e.g. to `<Qt/qimage.h>`. 