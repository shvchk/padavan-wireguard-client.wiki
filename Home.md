0. You will need a firmware with WireGuard support, like [padavan-ng from Alexey](https://gitlab.com/dm38/padavan-ng), on your router up and running
1. Clone this repo: `git clone https://github.com/shvchk/padavan-wireguard-client.git`
2. Edit `wireguard/conf.sh` to match your desired configuration
3. Upload files to your router (to `/etc/storage`): `scp -r padavan-wireguard-client/* admin@192.168.1.1:/etc/storage`  
  **CAUTION!** This will overwrite customization scripts that run after router is started (`started_script.sh`) and after firewall rules are restarted (`post_iptables_script.sh`), which is ok by default, but if you have some modifications in these, save them before uploading or do not upload those particular files.
4. Test:
    - SSH into your router and start WireGuard client: `/etc/storage/wireguard/client.sh start`
    - Check if internet is working fine from your devices
    - In case of problems, stop WireGuard client on your router with `/etc/storage/wireguard/client.sh stop`
    - To debug, uncomment debug sections in `/etc/storage/wireguard/client.sh` and start client again.
    - If you connect to your provider via some tunnel, like L2TP, you will need additional traffic rules.
5. After you made sure everything is working fine, configure WireGuard to start automatically:
    - Uncomment/add WireGuard starting script `/etc/storage/wireguard/client.sh start` in `/etc/storage/started_script.sh` or in `Customization` → `Scripts` → `Run After Router Started` in your router UI
    - Uncomment/add WireGuard traffic rules script `/etc/storage/wireguard/traffic_rules.sh enable` in `/etc/storage/post_iptables_script.sh` or in `Customization` → `Scripts` → `Run After Firewall Rules Restarted` in your router UI
6. Save changes: `mtd_storage.sh save`
7. Restart router
