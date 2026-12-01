# gee apps

Desktop apps for Debian and Ubuntu (amd64):

| Package | What it is |
| --- | --- |
| `geesuite` | Launcher for the apps below (installs them too) |
| `geemail` | Email client for any IMAP/SMTP account (Turkish interface) |
| `geepresent` | Presentation editor that opens and saves `.pptx` |
| `geewrite` | Word processor that opens and saves `.docx` |

## Install from the Snap Store

Works out of the box on Ubuntu and on any distro with snap:

```sh
sudo snap install geesuite geemail geepresent geewrite
```

Pages: [geesuite](https://snapcraft.io/geesuite) · [geemail](https://snapcraft.io/geemail) · [geepresent](https://snapcraft.io/geepresent) · [geewrite](https://snapcraft.io/geewrite)

## Install with apt

```sh
curl -fsSL https://github.com/Mwixy/gee-apps/releases/download/apt/install.sh | sudo sh -s -- https://github.com/Mwixy/gee-apps/releases/download/apt
```

Or by hand:

```sh
sudo curl -fsSL https://github.com/Mwixy/gee-apps/releases/download/apt/gee-archive-keyring.gpg -o /usr/share/keyrings/gee-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/gee-archive-keyring.gpg] https://github.com/Mwixy/gee-apps/releases/download/apt ./" | sudo tee /etc/apt/sources.list.d/gee.list
sudo apt update
sudo apt install geesuite
```

Install a single app instead with `sudo apt install geewrite` (or `geemail`, `geepresent`).
Updates arrive through `sudo apt upgrade`.

## Remove

```sh
sudo apt remove geesuite geemail geepresent geewrite
sudo rm /etc/apt/sources.list.d/gee.list /usr/share/keyrings/gee-archive-keyring.gpg
```

The repository is signed. Key fingerprint: `96F5 2778 9888 A9ED D85C C557 B33C D8B3 4835 C148`
