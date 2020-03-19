```
sudo apt install snapcraft
snapcraft --use-lxd 

#Test
sudo snap install --devmode --dangerous tapaal*.snap 
sudo snap install review-tools
review-tools.snap-review *.snap

#Upload 
snapcraft login
snapcraft push --release=edge tapaal_*.snap
```