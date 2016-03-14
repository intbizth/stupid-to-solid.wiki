คำสั่ง sencha จะใช้งานได้ ต้องเพิ่ม Alias ใน Zsh

`subl ~/.zshrc`

เพิ่ม...

`alias sencha="~/bin/Sencha/Cmd/sencha"`

***

:bulb: Tip:
Zsh เพิ่ม Alias ได้ด้วย

`alias saw="sencha app watch"`

`alias sencha_dir="cd ~/Documents/sencha-apps/"`

`alias sencha_moboque="cd ~/Documents/sencha-apps/sencha/apps/moboque/"`

`alias sencha_restart="sencha_dir && sf server:stop && sf server:start --force && sencha_moboque && open http://127.0.0.1:8000/logout && sencha app watch"`

ฯลฯ