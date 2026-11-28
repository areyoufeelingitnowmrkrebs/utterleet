# UtterLEET
Hacker green on smoked glass for KDE Plasma.
> Made with Google Antigravity

## Depends
* KDE Plasma 6
* Kvantum Theme Manager
* KWin Effect: Glass

## Screenshot
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/cf427ff6-1e21-4844-ae14-b4fa9a526722" />

## Install
### Dependencies
```
sudo pacman -S plasma-meta kvantum \
paru -S kwin-effects-glass-git
```

### Theme
```
# Clone repo
git clone https://github.com/areyoufeelingitnowmrkrebs/utterleet \

# Create directories
mkdir -p ~/.local/share/plasma/desktoptheme \
mkdir -p ~/.local/share/aurorae/themes \
mkdir -p ~/.local/share/color-schemes \
mkdir -p ~/.local/share/konsole \
mkdir -p ~/.config/Kvantum \

# Copy theme files
cp -r utterleet/Konsole.colorscheme ~/.local/share/konsole/UtterLEET.colorscheme \
cp -r utterleet/Plasma.colors ~/.local/share/color-schemes/UtterLEET.colors \
cp -r utterleet/desktoptheme ~/.local/share/plasma/desktoptheme/UtterLEET \
cp -r utterleet/aurorae ~/.local/share/aurorae/themes/UtterLEET \
cp -r utterleet/Kvantum ~/.config/Kvantum/UtterLEET
```

> *Don't forget to actually enable these themes after installing them.*
