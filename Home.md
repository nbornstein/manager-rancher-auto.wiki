# TODO

1. salt minion is already configured in OSImage filesystem, is there a way to set the salt master URL and activation key at build time or do we just have to edit the file in the kiwi tree? (see https://github.com/nbornstein/manager-rancher-auto/blob/hackweek-2023/OSImage/Image-sle15sp4-JeOS/root/etc/salt/minion.d/susemanager.conf for example)
3. Complete implementation for rke2 copied from k3s.
4. Parameterize rancher manager URL in register-rancher.sh
5. What if I want to configure multiple clusters at the same time? k3s server node name is hardcoded in state files.
6. Finish documentation (https://github.com/nbornstein/manager-rancher-auto/tree/hackweek-2023)

# DONE
1. In salt pillar init.sls, need to have a variable for k3s master node and token (https://github.com/nbornstein/manager-rancher-auto/blob/hackweek-2023/salt/pillar/k3s/init.sls). Probably something similar for rke2? Implementation uses Jinja and the new lib.sls file.
