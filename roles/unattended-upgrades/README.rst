unattended-upgrades
===================

Security updates that install by themselves without restarting services, for
Debian and Ubuntu hosts that run lab infrastructure.

The role does nothing unless ``unattended_upgrades_enabled`` is true.  When it
is, the role:

- Writes ``/etc/needrestart/conf.d/50-no-auto-restart.conf`` (only if
  ``/etc/needrestart`` exists) so needrestart lists the services that need a
  restart instead of restarting them.  On Ubuntu, apt otherwise runs
  needrestart in a mode that restarts services itself after a library update.
- Writes ``/etc/apt/apt.conf.d/52unattended-upgrades-local``: daily package
  list refresh and unattended upgrade, no automatic reboot, logging to syslog,
  and a ``Unattended-Upgrade::Package-Blacklist``.  The role fails if another
  file in ``apt.conf.d`` overrides the periodic settings; it removes no file.
- Unmasks ``apt-daily.service``, ``apt-daily.timer``,
  ``apt-daily-upgrade.service``, ``apt-daily-upgrade.timer`` and
  ``unattended-upgrades.service``, installs ``unattended-upgrades`` and enables
  the two timers.

Setting the variable back to false does not undo any of this.

The blacklist holds every package whose upgrade restarts, reloads or replaces a
running service.  Those packages, and reboots for a new kernel, are left for a
maintenance window.  ``needrestart -b`` lists what is waiting for a restart.

Variables
+++++++++

``unattended_upgrades_enabled: false``
  Set to true per host or group in the inventory.

``unattended_upgrades_blacklist``
  Packages that own a service on most hosts (systemd, openssh, nginx, ...).
  Each entry is a Python regex matched from the start of the package name, so
  ``systemd`` also covers ``systemd-resolved`` and ``cron$`` covers only
  ``cron``.

``unattended_upgrades_blacklist_extra: []``
  Packages that own a service on this host or group.  To build it, list the
  active units and the packages that ship them, for example with
  ``systemctl list-units --type=service --state=active`` and ``dpkg -S``.

Usage
+++++

The ``teuthology`` role depends on this role and passes its own
``teuthology_unattended_upgrades_blacklist`` as the extra list, so a teuthology
host only needs ``unattended_upgrades_enabled: true`` in its ``host_vars``::

    ansible-playbook teuthology.yml --limit soko04.front.sepia.ceph.com --tags unattended-upgrades

Any other host needs the role in a play and both variables in its
``host_vars``.  soko01 (inventory group ``public_facing``; DNS, DHCP, PXE, VPN,
firewall bouncer, samba, time) is not wired into a playbook yet.  It needs the
role and::

    unattended_upgrades_enabled: true
    unattended_upgrades_blacklist_extra:
      - "dnsmasq"
      - "wireguard"
      - "samba"
      - "libwbclient"
      - "libsmbclient"
      - "python3-samba"
      - "libldb"
      - "python3-ldb"
      - "chrony$"
      - "ifupdown"
      - "iperf3$"
      - "crowdsec"

Check the result on the host with ``unattended-upgrade --dry-run -d``.
