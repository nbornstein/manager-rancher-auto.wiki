# TODO

1. salt minion is already configured in OSImage filesystem, need a way to set the salt master URL and activation key at build time. (see https://github.com/nbornstein/manager-rancher-auto/blob/hackweek-2023/OSImage/Image-sle15sp4-JeOS/root/etc/salt/minion.d/susemanager.conf for example)
2. In salt pillar init.sls, need to have a variable for k3s master node and token (https://github.com/nbornstein/manager-rancher-auto/blob/hackweek-2023/salt/pillar/k3s/init.sls). Probably something similar for rke2?
3. Complete implementation for rke2 copied from k3s.
4. Finish documentation (https://github.com/nbornstein/manager-rancher-auto/tree/hackweek-2023)
