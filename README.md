# fjärrstyr

Swedish for "remote control". A small Bash script from 2020 that connects to saved SSH servers by name
and changes the colours of the terminal while you're there, so you can see which window is someone
else's machine before you type `reboot` in it.

![Connecting to a server: the terminal changes colour and changes back on exit](fjärrstyr.gif)

- Saved servers in a plain text file, with tab completion in Bash.
- Checks that port 22 answers before it tries to connect.
- Switches the colour scheme in Konsole and switches back when you log out. In other terminals
  everything works except the colours.
- Sets `TERM` to something the server recognises if you use Alacritty.

The program speaks Swedish.

## Install

Needs `ssh`, `netcat` and Bash. Written for Linux. It should also run under WSL, and on macOS if you
have a command called `netcat`.

```bash
git clone https://github.com/albinhenriksson/fjarrstyr
cd fjarrstyr
sudo ln -s "$(realpath fjärrstyr)" /usr/local/bin/

# tab completion
echo "source \"$(realpath _fjärrstyr)\"" >> ~/.bashrc
```

For the colours, create a Konsole colour scheme called `SSH`. The script goes back to `Breeze`
afterwards.

## Use

Put your servers in `~/.fjärrstyr`, one per line, as name, user and address:

```
web      albin  example.com
desktop  albin  192.168.1.42
```

| Command | Does |
|---|---|
| `fjärrstyr web` | connects to the saved server `web` |
| `fjärrstyr` | asks for user and address |
| `fjärrstyr -l` | lists saved servers |
| `fjärrstyr -h` | shows help |
