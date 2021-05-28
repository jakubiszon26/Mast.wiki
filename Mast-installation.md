# Install from releases
The easiest way to install Mast is to download the package from [here](https://github.com/jakubiszon26/Mast/releases)
1. Unpack the archive
```
tar -xf Mast.1.0.alpha.tar.xz
```
2. Make Mast executable
```
cd "Mast 1.0 alpha"
chmod +x Mast.sh
cd bin
chmod +x Mast
```
3. run Mast.sh
```
./Mast.sh
```
4. Authenticate with your password and Mast is ready to go

You can add Mast.sh to your start menu

# If the mast was compiled
If the mast was compiled from its source code then there is no script that runs it through pkexec. Thanks to pkexec you can authorize access to permissions via gui. This allows you to run the script (file with .sh) directly through the nemo file manager that comes with the cinnamon desktop environment. The script also gives you the ability to include Mast in the start menu.

### How to create run script
Creating this script is a trivial task. You can do this through command line or via gui. it's your choice.
#### Command line way
1. Create file named `Mast.sh`
```
touch Mast.sh
```
2. Edit this file with your favorite text editor. For me it's nano
```
nano Mast.sh
```
3. Often, you need to use a different keyboard shortcut to paste something in the terminal than in other cases. Most likely it will be `ctrl + shift + v` Paste this:
```
pkexec ./Mast
```
4. Make script executable
```
chmod +x Mast.sh
```
5. Run script
```
./Mast.sh
```

Now you can add this script to your start menu to make it simplest to run Mast.

