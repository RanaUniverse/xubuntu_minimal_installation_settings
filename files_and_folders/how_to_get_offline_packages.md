## Here is the informations on how i get the official .deb files (packages & dependencies) from internet and saved those.





### The Steps i am following in each of the download steps...

```
sudo dpkg -i *.deb
```

### 1. sudo apt install thunar-archive-plugin

```
sudo apt-get install --print-uris --yes thunar-archive-plugin | grep ^\' | cut -d\' -f2 > 1_packages_thunar-archive-plugin.txt

mkdir 1_dependencies_thunar-archive-plugin

cd 1_dependencies_thunar-archive-plugin

wget -i ../1_packages_thunar-archive-plugin.txt
```


### 2. sudo apt install xfce4-clipman-plugin

```
sudo apt-get install --print-uris --yes xfce4-clipman-plugin | grep ^\' | cut -d\' -f2 > 2_packages_xfce4_-clipman-plugin.txt

mkdir 2_dependencies_xfce4-clipman-plugin

cd 2_dependencies_xfce4-clipman-plugin

wget -i ../2_packages_xfce4_-clipman-plugin.txt 
``` 



### 3. sudo apt install xfce4-systemload-plugin

```
sudo apt-get install --print-uris --yes xfce4-systemload-plugin | grep ^\' | cut -d\' -f2 > 3_packages_xfce4-systemload-plugin.txt

mkdir 3_dependencies_xfce4-systemload-plugin

cd 3_dependencies_xfce4-systemload-plugin

wget -i ../3_packages_xfce4-systemload-plugin.txt
```


### 4. sudo apt install xfce4-eyes-plugin

```
sudo apt-get install --print-uris --yes xfce4-eyes-plugin | grep ^\' | cut -d\' -f2 > 4_packages_xfce4-eyes-plugin.txt

mkdir 4_dependencies_xfce4-eyes-plugin

cd 4_dependencies_xfce4-eyes-plugin

wget -i ../4_packages_xfce4-eyes-plugin.txt
```


<!-- Below will use to wifi will work from now. -->

### 5 in 26.04 LTS i will do the things of:
`
Same AS Doing This below is Below

sudo apt install -y broadcom-sta-dkms network-manager-gnome linux-headers-$(uname -r) build-essential
`

```
mkdir 5_dependencies_wifi
cd 5_dependencies_wifi

sudo apt-get install --print-uris --yes \
  linux-headers-$(uname -r) build-essential broadcom-sta-dkms network-manager-gnome \
  | grep "^'" | cut -d"'" -f2 > ../5_packages_wifi.txt

wget -i ../5_packages_wifi.txt
```






### 6 & 7: For Bluetooth Connections i need to follow the below things.
In 26.04 i still has some problem about the bluetooth. ???

Below is the reasons and some information about the bluetooth settings...

```
✅🔧 **Working setup:**
sudo apt install blueman

🎯🎧 **Solved connection issues (phone & headphone):**
sudo apt install pipewire-audio 

❓🤔 **Not tested (might not be needed, maybe for future):**
sudo apt install pipewire-pulse

✅📦 **Already installed:**
sudo apt install bluez
sudo apt install wireplumber

📦🚫 **Included in Blueman (no need to install separately):**
sudo apt install pulseaudio-module-bluetooth
```




### 6. sudo apt install blueman 

```
sudo apt-get install --print-uris --yes blueman  | grep ^\' | cut -d\' -f2 > 6_packages_bluetooth-blueman.txt

mkdir 6_dependencies_bluetooth-blueman

cd 6_dependencies_bluetooth-blueman

wget -i ../6_packages_bluetooth-blueman.txt
```


### Delete 2 Packages (Bluetooth):
I need to delete the 2 packages so that it will not conflict with the bluetooth packages.
```
sudo apt remove -y pulseaudio pulseaudio-module-bluetooth
```


### 7. sudo apt install pipewire-audio 

```
sudo apt-get install --print-uris --yes pipewire-audio | grep ^\' | cut -d\' -f2 > 7_packages_pipewire-audio.txt

mkdir 7_dependencies_pipewire-audio

cd 7_dependencies_pipewire-audio

wget -i ../7_packages_pipewire-audio.txt
```


Below will do after upper is done.
```
The following packages will be REMOVED:
  pulseaudio pulseaudio-module-bluetooth
  
sudo apt remove pulseaudio pulseaudio-module-bluetooth
```





### 8. xfce4 Docklike Panel (Different Ways To install)

### 26.04 
i dont need upper like in this os i have this present already.
This version make install easy just by normal apt apps.


```
sudo apt-get install --print-uris --yes xfce4-docklike-plugin | grep ^\' | cut -d\' -f2 > 8_packages_xfce4-docklike-plugin.txt

mkdir -p 8_dependencies_xfce4-docklike-plugin

cd 8_dependencies_xfce4-docklike-plugin

wget -i ../8_packages_xfce4-docklike-plugin.txt
```





### 9. Redshift For Night Like red color
`sudo apt install redshift redshift-gtk`

```
sudo apt-get install --print-uris --yes redshift redshift-gtk | grep ^\' | cut -d\' -f2 > 9_packages_redshift.txt

mkdir 9_dependencies_redshift

cd 9_dependencies_redshift

wget -i ../9_packages_redshift.txt
```

To use Redshift i need to use my custom good way to use this so i should make some terminal shortctus. Now i need to install this, and then use the terminal shortcut as mentioned below:

```
echo "The redshift will install in this machine to control the night light."

sudo dpkg -i 9_dependencies_redshift/*.deb

echo "Terminal Shortcut to start & stop the redshift has been added."

./files_and_folders/terminal_alias_for_redshift.sh 

echo "The Redshift has been installed Successfully."
```









### 10. Bucklespring Build From Source
I keep the bucklespring zip file from the link below and the date is last commit date.

I need to download [zip of bucklespring](https://github.com/zevv/bucklespring)...
The Steps are written in this repo, below is just for my offline installation.`
```
sudo apt-get install --print-uris --yes libopenal-dev libalure-dev libxtst-dev pkg-config | grep ^\' | cut -d\' -f2 > 10_packages_bucklespring_build_from_source.txt

mkdir 10_dependencies_bucklespring_build_from_source
cd 10_dependencies_bucklespring_build_from_source/

wget -i ../10_packages_bucklespring_build_from_source.txt

```
Upper is the dependencies it need to make the installation of this available.
After this i will install all those so that i can make buckle from source.

This has been written in the installation_script.sh file.
And then i need ot use the alias shortcuts names.

```
./files_and_folders/terminal_alias_for_bucklespring.sh
```





### 11. sudo apt install mousepad
```
sudo apt-get install --print-uris --yes mousepad | grep ^\' | cut -d\' -f2 > 11_packages_mousepad.txt

mkdir 11_dependencies_mousepad

cd 11_dependencies_mousepad

wget -i ../11_packages_mousepad.txt
```





### 12. sudo apt install mugshot

```
sudo apt-get install --print-uris --yes mugshot | grep ^\' | cut -d\' -f2 > 12_packages_mugshot.txt

mkdir 12_dependencies_mugshot

cd 12_dependencies_mugshot

wget -i ../12_packages_mugshot.txt
```





### 13. sudo apt install eog
```
sudo apt-get install --print-uris --yes eog | grep ^\' | cut -d\' -f2 > 13_packages_eog.txt

mkdir 13_dependencies_eog

cd 13_dependencies_eog

wget -i ../13_packages_eog.txt
```





### 14. sudo apt install git
I am newly adding git ie, a version control system this help to track changes in my files if i wish. This is one of the important application i think to use. So i add this newly.
```
sudo apt-get install --print-uris --yes git | grep ^\' | cut -d\' -f2 > 14_packages_git.txt

mkdir 14_dependencies_git

cd 14_dependencies_git

wget -i ../14_packages_git.txt
```


### 15. sudo apt install kazam
This Kazam is a Screen Recorder Application, this is lightweight and easy to use by the application only.
```
sudo apt-get install --print-uris --yes kazam | grep ^\' | cut -d\' -f2 > 15_packages_kazam.txt

mkdir 15_packages_kazam

cd 15_packages_kazam

wget -i ../15_packages_kazam.txt
```






