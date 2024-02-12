If you want to sideload iOS apps

# Install

```sh
sudo pacman -S usbmuxd libimobiledevice
curl https://raw.githubusercontent.com/powenn/AltServer-Linux-PyScript/rewrite/main.py > main.py
sudo pacman -S python-requests
docker pull nyamisty/alt_anisette_server
docker run -d --rm -p 6969:6969 -it nyamisty/alt_anisette_server
export ALTSERVER_ANISETTE_SERVER=http://127.0.0.1:6969/
python3 main.py
```