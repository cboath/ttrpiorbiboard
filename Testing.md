systemctl status orbiboard-display orbiboard-module@weather orbiboard-module@claude_usage
journalctl -u orbiboard-display -n 50 --no-pager
ls -la /run/orbiboard/frames/



sudo cp systemd/orbiboard-display.service systemd/orbiboard-module@.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl restart orbiboard-display
sudo systemctl restart orbiboard-module@weather orbiboard-module@claude_usage
systemctl status orbiboard-display orbiboard-module@weather orbiboard-module@claude_usage





On the Pi, run:


systemctl is-active orbiboard-display orbiboard-module@weather orbiboard-module@claude_usage
If any of those say active, stop them before running the standalone test:


sudo systemctl stop orbiboard-display orbiboard-module@weather orbiboard-module@claude_usage
python3 scripts/test_display.py
Then restart them afterward:


sudo systemctl start orbiboard-display orbiboard-module@weather orbiboard-module@claude_usage


Check sudo systemctl status orbiboard-module@bambu_printer on the Pi first; if it's not running, sudo systemctl enable --now orbiboard-module@bambu_printer should bring the third screen up without touching anything hardware-related.




● orbinfo
    State: running
    Units: 396 loaded (incl. loaded aliases)
     Jobs: 0 queued
   Failed: 0 units
    Since: Wed 1969-12-31 18:00:04 CST; 56 years 7 months ago
  systemd: 257.9-1~deb13u1+rpi1
  Tainted: unmerged-bin
   CGroup: /
           ├─init.scope
           │ └─1 /sbin/init splash
           ├─system.slice
           │ ├─NetworkManager.service
           │ │ └─697 /usr/sbin/NetworkManager --no-daemon
           │ ├─accounts-daemon.service
           │ │ └─617 /usr/libexec/accounts-daemon
           │ ├─avahi-daemon.service
           │ │ ├─619 "avahi-daemon: running [orbinfo.local]"
           │ │ └─630 "avahi-daemon: chroot helper"
           │ ├─bluetooth.service
           │ │ └─620 /usr/libexec/bluetooth/bluetoothd
           │ ├─cron.service
           │ │ └─623 /usr/sbin/cron -f
           │ ├─dbus.service
           │ │ └─624 /usr/bin/dbus-daemon --system --address=systemd: --nofork >
           │ ├─lightdm.service
           │ │ └─854 /usr/sbin/lightdm
           │ ├─nfs-blkmap.service
           │ │ └─566 /usr/sbin/blkmapd
           │ ├─orbiboard-display.service
           │ │ └─2366 /usr/bin/python3 -m orbiboard.display.server
           │ ├─polkit.service
           │ │ └─713 /usr/lib/polkit-1/polkitd --no-debug --log-level=notice
           │ ├─rpcbind.service
           │ │ └─540 /usr/sbin/rpcbind -f -w
           │ ├─ssh.service
           │ │ └─857 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"
           │ ├─system-orbiboard\x2dmodule.slice
           │ │ ├─orbiboard-module@bambu_printer.service
           │ │ │ └─2371 /usr/bin/python3 -m orbiboard.modules.runner --module b>
           │ │ ├─orbiboard-module@claude_usage.service
           │ │ │ └─2369 /usr/bin/python3 -m orbiboard.modules.runner --module c>
           │ │ ├─orbiboard-module@clock.service
           │ │ │ └─2370 /usr/bin/python3 -m orbiboard.modules.runner --module c>
           │ │ ├─orbiboard-module@stocks.service
           │ │ │ └─1463 /usr/bin/python3 -m orbiboard.modules.runner --module s>
           │ │ └─orbiboard-module@weather.service
           │ │   └─2367 /usr/bin/python3 -m orbiboard.modules.runner --module w>
           │ ├─system-serial\x2dgetty.slice
           │ │ └─serial-getty@ttyS0.service
           │ │   └─874 /sbin/agetty -o "-- \\u" --noreset --noclear --keep-baud>
           │ ├─systemd-journald.service
           │ │ └─280 /usr/lib/systemd/systemd-journald
           │ ├─systemd-logind.service
           │ │ └─636 /usr/lib/systemd/systemd-logind
           │ ├─systemd-timesyncd.service
           │ │ └─323 /usr/lib/systemd/systemd-timesyncd
           │ ├─systemd-udevd.service
           │ │ └─udev
           │ │   └─333 /usr/lib/systemd/systemd-udevd
           │ ├─udisks2.service
           │ │ └─637 /usr/libexec/udisks2/udisksd
           │ └─wpa_supplicant.service
           │   └─699 /usr/sbin/wpa_supplicant -u -s -O "DIR=/run/wpa_supplicant>
           └─user.slice
             └─user-1000.slice
               ├─session-1.scope
               │ ├─ 873 lightdm --session-child 11 14
               │ ├─ 915 /usr/bin/labwc -m
               │ ├─ 971 /usr/bin/ssh-agent /usr/bin/labwc-pi
               │ ├─1029 /bin/sh /usr/bin/lwrespawn /usr/bin/pcmanfm-pi
               │ ├─1030 /bin/sh /usr/bin/lwrespawn /usr/bin/wf-panel-pi
               │ ├─1031 /usr/bin/kanshi
               │ ├─1057 /usr/libexec/polkit-mate-authentication-agent-1
               │ ├─1061 systemd-inhibit --what=handle-power-key rpi-gui-nop
               │ ├─1086 /usr/bin/wf-panel-pi
               │ ├─1088 rpi-gui-nop
               │ ├─1089 /bin/sh /usr/bin/pcmanfm-pi
               │ ├─1091 pcmanfm --desktop
               │ ├─1240 /usr/lib/menu-cache/menu-cached /run/user/1000/menu-cac>
               │ ├─1403 /usr/bin/x-terminal-emulator
               │ ├─1414 bash
               │ ├─1420 /usr/bin/mousepad
               │ ├─2381 systemctl status
               │ └─2382 pager
               ├─session-3.scope
               │ ├─ 870 "login -- ttr"
               │ └─1099 -bash
               └─user@1000.service
                 ├─app.slice
                 │ ├─dconf.service
                 │ │ └─1431 /usr/libexec/dconf-service
                 │ ├─mpris-proxy.service
                 │ │ └─928 /usr/bin/mpris-proxy
                 │ ├─xdg-desktop-portal-gtk.service
                 │ │ └─1185 /usr/libexec/xdg-desktop-portal-gtk
                 │ └─xdg-desktop-portal-wlr.service
                 │   └─1223 /usr/libexec/xdg-desktop-portal-wlr
                 ├─init.scope
                 │ ├─884 /usr/lib/systemd/systemd --user
                 │ └─886 "(sd-pam)"
                 └─session.slice
                   ├─dbus.service
                   │ └─910 /usr/bin/dbus-daemon --session --address=systemd: -->
                   ├─filter-chain.service
                   │ └─912 /usr/bin/pipewire -c filter-chain.conf
                   ├─gvfs-afc-volume-monitor.service
                   │ └─1204 /usr/libexec/gvfs-afc-volume-monitor
                   ├─gvfs-daemon.service
                   │ ├─1138 /usr/libexec/gvfsd
                   │ ├─1146 /usr/libexec/gvfsd-fuse /run/user/1000/gvfs -f
                   │ ├─1226 /usr/libexec/gvfsd-trash --spawner :1.19 /org/gtk/g>
                   │ ├─1728 /usr/libexec/gvfsd-network --spawner :1.19 /org/gtk>
                   │ └─1738 /usr/libexec/gvfsd-dnssd --spawner :1.19 /org/gtk/g>
                   ├─gvfs-goa-volume-monitor.service
                   │ └─1211 /usr/libexec/gvfs-goa-volume-monitor
                   ├─gvfs-gphoto2-volume-monitor.service
                   │ └─1217 /usr/libexec/gvfs-gphoto2-volume-monitor
                   ├─gvfs-metadata.service
                   │ └─1435 /usr/libexec/gvfsd-metadata
                   ├─gvfs-mtp-volume-monitor.service
                   │ └─1196 /usr/libexec/gvfs-mtp-volume-monitor
                   ├─gvfs-udisks2-volume-monitor.service
                   │ └─1184 /usr/libexec/gvfs-udisks2-volume-monitor
                   ├─pipewire-pulse.service
                   │ └─914 /usr/bin/pipewire-pulse
                   ├─pipewire.service
                   │ └─911 /usr/bin/pipewire
                   ├─wireplumber.service
                   │ └─913 /usr/bin/wireplumber
                   ├─xdg-desktop-portal.service
                   │ └─1168 /usr/libexec/xdg-desktop-portal
                   ├─xdg-document-portal.service
                   │ ├─1173 /usr/libexec/xdg-document-portal
                   │ └─1179 fusermount3 -o rw,nosuid,nodev,fsname=portal,auto_u>
                   └─xdg-permission-store.service
                     └─1015 /usr/libexec/xdg-permission-store
