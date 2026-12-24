<p align="center">
  <img src="https://raw.githubusercontent.com/endeavouros-team/artwork-images-logo/refs/heads/master/eos-sway/force-knowledge-header.svg" alt="Firefox just opened itself. It's homework." width="100%">
</p>

## Browser is autostarting at each login?

Open `~/.config/sway/config.d/autostart`
Add `#` at the start of the line (commenting the line) to disable auto start at login:

```
# autostart apps
exec xdg-open https://github.com/endeavouros-team/endeavouros-sway-setup/blob/main/force-knowledge.md
```

After saving the autostart config browser will not auto start at login:

```
# autostart apps
#exec firefox https://github.com/endeavouros-team/endeavouros-sway-setup/blob/main/force-knowledge.md
```

## On a VM and cursor has issues showing, or behave bad?

edit [~/.profile](https://github.com/endeavouros-team/endeavouros-sway-setup/blob/main/skel/.profile) like: `nano ~/.profile` or `xed ~/.profile` and uncomment (remove leading # in front of the line)

```
# uncomment if running in qemu and cursor is upside down
#export WLR_RENDERER=pixman
# may needed in VMs to show cursor correctly
export WLR_NO_HARDWARE_CURSORS=1
``` 

And restart session or reboot.

---

**Dive into configuring your Sway WM setup:**

Start reading here: [Readme.md](https://github.com/endeavouros-team/endeavouros-sway-setup/blob/main/README.md#dive-into-configuring-your-sway-wm-setup)


## Help

Still having questions? ask for help on [EndeavourOS Forum](https://forum.endeavouros.com/).
Or join the helpchat at telegram: [EndeavourOS-Chat](https://t.me/Endeavouros).
