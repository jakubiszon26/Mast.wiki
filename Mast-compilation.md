# Mast compilation

Mast compilation is easy process.

## Initial requirements:
- Installed qt (6.04) from [here](https://www.qt.io/download-open-source?hsCtaTracking=9f6a2170-a938-42df-a8e2-a9f0b1d6cdce%7C6cb0de4f-9bb5-4778-ab02-bfb62735f3e5)
- Installed build-essential

## Getting started
1.
```bash
sudo apt install build-essential
```
2. Install qt from here [here](https://www.qt.io/download-open-source?hsCtaTracking=9f6a2170-a938-42df-a8e2-a9f0b1d6cdce%7C6cb0de4f-9bb5-4778-ab02-bfb62735f3e5)

3. Get Mast source code
```bash
git clone https://github.com/jakubiszon26/Mast.git
```
4. 
```bash
cd Mast && cd Mast
```
## preparing a compilation
1. Make sure that your qmake uses qt6
```bash
qmake -v
```
Sample correct output:
```
jakub@jakubiszon:~/Pulpit/Mast$ /home/jakub/Qt/6.0.4/gcc_64/bin/./qmake -v
QMake version 3.1
Using Qt version 6.0.4 in /home/jakub/Qt/6.0.4/gcc_64/lib
```
2.1. Interprate files as files to be built
```bash
qmake -project
```
2.2. Edit Mast.pro file
You should append ```QT += widgets``` under ```INCLUDEPATH += .```

Example Mast.pro:
```pro
TEMPLATE = app
TARGET = Mast
INCLUDEPATH += .
QT += widgets

HEADERS += apt_preferences.h \
           bootloader.h \
           hardware_info.h \
           hostname.h \
           mastwindow.h \
           services_manager.h \
           system_info_form.h
FORMS += apt_preferences.ui \
         bootloader.ui \
         hardware_info.ui \
         hostname.ui \
         mastwindow.ui \
         services_manager.ui \
         system_info_form.ui
SOURCES += apt_preferences.cpp \
           bootloader.cpp \
           hardware_info.cpp \
           hostname.cpp \
           main.cpp \
           mastwindow.cpp \
           services_manager.cpp \
           system_info_form.cpp
RESOURCES += assets.qrc
TRANSLATIONS += Mast_en_US.ts
```
2.3. Finally generate Makefile 
```bash
qmake
```
## Compilation

```bash
make
```

## Run Mast
```bash
sudo ./Mast
```
You've succesfuly compiled Mast

## Common problems
1. ```make``` failed

Make sure again that your qmake is using qt6. If your qt and qmake installation folder is `/home/$USER/Qt/6.XX/gcc_64/bin/qmake` propably you need to use: ```/home/$USER/Qt/6.XX/gcc_64/bin/./qmake``` instead of only `qmake`









