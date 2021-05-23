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









