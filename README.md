<!-- DOCSIBLE START -->

# 📃 Collection overview

**Namespace**: jeffpullen

**Name**: netmaker

**Version**: 1.0.0

**Authors**:

- your name <example@domain.com>

## Description

your collection description



## Roles

### [netmaker](http://example.com/repository/-/tree/main/roles/netmaker)

### [run](http://example.com/repository/-/tree/main/roles/run)

## Roles vars

# [netmaker](http://example.com/repository/-/tree/main/roles/netmaker)

Description: Not available.





### netmaker Defaults

**These are static variables with lower priority**

#### netmaker File: [defaults/main.yml](http://example.com/repository/-/tree/main/roles/netmaker/defaults/main.yml)

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [netmaker_base_domain](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L4)   | str   |  |    
| [netmaker_nc_version](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L7)   | str   | `v1.0.0` |    
| [netmaker_ui_image_tag](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L8)   | str   | `v1.0.0` |    
| [netmaker_server_image_tag](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L9)   | str   | `v1.0.0` |    
| [netmaker_version](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L11)   | str   | `v1.0.0` |    
| [netmaker_caddy_image_tag](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L14)   | str   | `2.8.4` |    
| [netmaker_yq_version](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L16)   | str   | `v4.31.1` |    
| [netmaker_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L19)   | str   | `root` |    
| [netmaker_group](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L20)   | str   | `root` |    
| [netmaker_mode](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L21)   | str   | `0640` |    
| [netmaker_dir](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L24)   | dict   | `{}` |    
| [netmaker_dir.path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L25)   | str   | `/root/netmaker` |    
| [netmaker_dir.owner](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L26)   | str   | `{{ netmaker_user }}` |    
| [netmaker_dir.group](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L27)   | str   | `{{ netmaker_group }}` |    
| [netmaker_dir.mode](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L28)   | str   | `0750` |    
| [netmaker_config_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L31)   | str   | `{{ netmaker_dir['path'] }}/netmaker.env` |    
| [netmaker_caddy_config_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L34)   | str   | `{{ netmaker_dir['path'] }}/Caddyfile` |    
| [netmaker_docker_compose_config_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L37)   | str   | `{{ netmaker_dir['path'] }}/docker-compose.yml` |    
| [netmaker_docker_compose_override_config_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L40)   | str   | `{{ netmaker_dir['path'] }}/docker-compose.override.yml` |    
| [netmaker_domain_type](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L47)   | str   | `custom` |    
| [netmaker_server_host](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L51)   | str   |  |    
| [netmaker_manage_dns](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L58)   | str   | `true` |    
| [netmaker_install_type](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L61)   | str   | `ce` |    
| [netmaker_install_core](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L64)   | bool   | `True` |    
| [netmaker_install_metrics](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L67)   | bool   | `True` |    
| [netmaker_install_prometheus](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L68)   | bool   | `True` |    
| [netmaker_install_grafana](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L69)   | bool   | `True` |    
| [netmaker_install_caddy](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L70)   | bool   | `True` |    
| [netmaker_grafana_admin_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L72)   | str   | `admin` |    
| [netmaker_domain_registration_email](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L77)   | str   |  |    
| [netmaker_allowed_email_domains](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L80)   | str   | `*` |    
| [netmaker_frontend_url](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L83)   | str   |  |    
| [netmaker_mq_username](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L90)   | str   | `netmaker` |    
| [netmaker_dns_mode](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L99)   | str   | `on` |    
| [netmaker_netclient_auto_update](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L100)   | str   | `enabled` |    
| [netmaker_api_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L101)   | int   | `8081` |    
| [netmaker_cors_allowed_origin](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L102)   | str   | `*` |    
| [netmaker_display_keys](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L103)   | str   | `on` |    
| [netmaker_database](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L104)   | str   | `sqlite` |    
| [netmaker_server_broker_endpoint](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L105)   | str   | `ws://mq:1883` |    
| [netmaker_verbosity](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L106)   | int   | `1` |    
| [netmaker_debug](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L107)   | str   | `off` |    
| [netmaker_rest_backend](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L108)   | str   | `on` |    
| [netmaker_disable_remote_ip_check](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L109)   | str   | `off` |    
| [netmaker_telemetry](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L110)   | str   | `on` |    
| [netmaker_auth_provider](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L111)   | NoneType   | `None` |    
| [netmaker_client_id](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L112)   | NoneType   | `None` |    
| [netmaker_client_secret](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L113)   | NoneType   | `None` |    
| [netmaker_azure_tenant](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L114)   | NoneType   | `None` |    
| [netmaker_oidc_issuer](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L115)   | NoneType   | `None` |    
| [netmaker_exporter_api_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L116)   | int   | `8085` |    
| [netmaker_jwt_validity_duration](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L117)   | int   | `43200` |    
| [netmaker_rac_restrict_to_single_network](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L118)   | str   | `false` |    
| [netmaker_caching_enabled](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L119)   | str   | `true` |    
| [netmaker_endpoint_detection](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L120)   | str   | `true` |    
| [netmaker_smtp_host](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L121)   | str   | `smtp.gmail.com` |    
| [netmaker_smtp_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L122)   | int   | `587` |    
| [netmaker_email_sender_address](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L123)   | NoneType   | `None` |    
| [netmaker_email_sender_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L124)   | NoneType   | `None` |    
| [netmaker_email_sender_password](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L125)   | NoneType   | `None` |    
| [netmaker_repo_base](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L131)   | str   | `https://raw.githubusercontent.com/gravitl/netmaker/` |    
| [netmaker_repo_branch](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L132)   | str   | `master` |    
| [netmaker_repo](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L133)   | str   | `{{ netmaker_repo_base }}/{{ netmaker_repo_branch }}` |    
| [netmaker_configs](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L137)   | list   | `[]` |    
| [netmaker_configs.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L154)   | dict   | `{}` |    
| [netmaker_configs.0.name](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L154)   | str   | `default_env` |    
| [netmaker_configs.0.dest](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L155)   | str   | `{{ netmaker_dir['path'] }}/netmaker.default.env` |    
| [netmaker_configs.0.source](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L156)   | str   | `{{ netmaker_repo }}/scripts/netmaker.default.env` |    
| [netmaker_configs.0.pro_only](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L157)   | bool   | `False` |    
| [netmaker_configs.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L158)   | dict   | `{}` |    
| [netmaker_configs.1.name](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L158)   | str   | `mosquitto_conf` |    
| [netmaker_configs.1.dest](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L159)   | str   | `{{ netmaker_dir['path'] }}/mosquitto.conf` |    
| [netmaker_configs.1.source](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L160)   | str   | `{{ netmaker_repo }}/docker/mosquitto.conf` |    
| [netmaker_configs.1.pro_only](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L161)   | bool   | `False` |    
| [netmaker_configs.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L162)   | dict   | `{}` |    
| [netmaker_configs.2.name](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L162)   | str   | `wait_sh` |    
| [netmaker_configs.2.dest](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L163)   | str   | `{{ netmaker_dir['path'] }}/wait.sh` |    
| [netmaker_configs.2.source](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L164)   | str   | `{{ netmaker_repo }}/docker/wait.sh` |    
| [netmaker_configs.2.mode](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L165)   | str   | `0750` |    
| [netmaker_configs.2.pro_only](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L166)   | bool   | `False` |    
| [netmaker_verify_host_requirements](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L169)   | bool   | `True` |    
| [netmaker_install_system_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L170)   | bool   | `True` |    
| [netmaker_install_yq_binary](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L171)   | bool   | `True` |    
| [netmaker_install_netmaker](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L172)   | bool   | `True` |    
| [netmaker_install_netclient](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L173)   | bool   | `True` |    
| [netmaker_extra_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L177)   | list   | `[]` |    
| [netmaker_server_firewall_rules](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L179)   | list   | `[]` |    
| [netmaker_server_firewall_rules.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L180)   | dict   | `{}` |    
| [netmaker_server_firewall_rules.0.comment](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L180)   | str   | `Allow HTTPS traffic for secure web connections (Caddy, Dashboard, REST API)` |    
| [netmaker_server_firewall_rules.0.proto](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L182)   | str   | `tcp` |    
| [netmaker_server_firewall_rules.0.port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L183)   | int   | `443` |    
| [netmaker_server_firewall_rules.0.rule](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L184)   | str   | `allow` |    
| [netmaker_server_firewall_rules.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L185)   | dict   | `{}` |    
| [netmaker_server_firewall_rules.1.comment](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L185)   | str   | `Allow HTTP traffic for Caddy, which uses port 80 to generate SSL/TLS certificates automatically` |    
| [netmaker_server_firewall_rules.1.proto](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L187)   | str   | `tcp` |    
| [netmaker_server_firewall_rules.1.port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L188)   | int   | `80` |    
| [netmaker_server_firewall_rules.1.rule](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L189)   | str   | `allow` |    
| [netmaker_server_firewall_rules.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L190)   | dict   | `{}` |    
| [netmaker_server_firewall_rules.2.comment](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L190)   | str   | `Allow WireGuard VPN traffic on UDP port 51821 for secure peer communication` |    
| [netmaker_server_firewall_rules.2.proto](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L192)   | str   | `udp` |    
| [netmaker_server_firewall_rules.2.port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L193)   | int   | `51821` |    
| [netmaker_server_firewall_rules.2.rule](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L194)   | str   | `allow` |    
| [netmaker_server_firewall_rules.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L195)   | dict   | `{}` |    
| [netmaker_server_firewall_rules.3.comment](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L195)   | str   | `Allow WireGuard VPN traffic on UDP port 51821 for secure peer communication` |    
| [netmaker_server_firewall_rules.3.proto](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L197)   | str   | `udp` |    
| [netmaker_server_firewall_rules.3.port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L198)   | int   | `443` |    
| [netmaker_server_firewall_rules.3.rule](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L199)   | str   | `allow` |    
| [netmaker_server_firewall_rules.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L200)   | dict   | `{}` |    
| [netmaker_server_firewall_rules.4.comment](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L200)   | str   | `Only log blocked connections` |    
| [netmaker_server_firewall_rules.4.logging](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L201)   | str   | `low` |    


### netmaker Vars

**These are variables with higher priority**
#### netmaker File: [vars/main.yml](http://example.com/repository/-/tree/main/roles/netmaker/vars/main.yml)

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [netmaker_yq_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L4)   | str   | `https://github.com/mikefarah/yq/releases/download` |    
| [netmaker_yq_dest](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L5)   | str   | `/usr/bin/yq` |    
| [netmaker_package_state](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L8)   | str   | `present` |    
| [netmaker_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L9)   | str   | `https://github.com/gravitl/netmaker/releases/download` |    
| [netmaker_nmctl_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L10)   | str   | `/usr/bin/nmctl` |    
| [netmaker_nc_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L11)   | str   | `https://github.com/gravitl/netclient/releases/download` |    
| [netmaker_nc_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L12)   | str   | `{{ netmaker_dir['path'] }}/netclient` |    
| [netmaker_ansible_extra_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L15)   | dict   | `{}` |    
| [netmaker_ansible_extra_packages.noble](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L16)   | list   | `[]` |    
| [netmaker_ansible_extra_packages.noble.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L17)   | str   | `python3-packaging` |    
| [netmaker_ansible_extra_packages.noble.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L18)   | str   | `which` |    
| [netmaker_ansible_extra_packages.bookworm](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L19)   | list   | `[]` |    
| [netmaker_ansible_extra_packages.bookworm.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L20)   | str   | `python3-packaging` |    
| [netmaker_ansible_extra_packages.bookworm.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L21)   | str   | `which` |    
| [netmaker_ansible_extra_packages.bullseye](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L22)   | list   | `[]` |    
| [netmaker_ansible_extra_packages.bullseye.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L23)   | str   | `python3-packaging` |    
| [netmaker_ansible_extra_packages.bullseye.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L25)   | str   | `debianutils` |    
| [netmaker_ansible_extra_packages.CentOS](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L26)   | list   | `[]` |    
| [netmaker_ansible_extra_packages.CentOS.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L27)   | str   | `dnf-plugins-core` |    
| [netmaker_ansible_extra_packages.CentOS.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L28)   | str   | `which` |    
| [netmaker_ansible_extra_packages.Fedora](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L29)   | list   | `[]` |    
| [netmaker_ansible_extra_packages.Fedora.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L30)   | str   | `dnf-plugins-core` |    
| [netmaker_ansible_extra_packages.Fedora.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L31)   | str   | `which` |    
| [netmaker_ansible_extra_packages.RedHat](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L32)   | list   | `[]` |    
| [netmaker_ansible_extra_packages.RedHat.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L33)   | str   | `dnf-plugins-core` |    
| [netmaker_ansible_extra_packages.RedHat.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L34)   | str   | `which` |    
| [netmaker_ansible_extra_packages.Amazon](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L35)   | list   | `[]` |    
| [netmaker_ansible_extra_packages.Amazon.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L36)   | str   | `dnf-plugins-core` |    
| [netmaker_ansible_extra_packages.Amazon.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L37)   | str   | `which` |    
| [netmaker_supported_os](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L39)   | list   | `[]` |    
| [netmaker_supported_os.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L40)   | str   | `CentOS` |    
| [netmaker_supported_os.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L41)   | str   | `Fedora` |    
| [netmaker_supported_os.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L42)   | str   | `RedHat` |    
| [netmaker_supported_os.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L43)   | str   | `Amazon` |    
| [netmaker_supported_os.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L44)   | str   | `Archlinux` |    
| [netmaker_supported_os.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L45)   | str   | `FreeBSD` |    
| [netmaker_supported_os.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L46)   | str   | `Alpine` |    
| [netmaker_supported_os.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L47)   | str   | `Debian` |    
| [netmaker_supported_os.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L48)   | str   | `Ubuntu` |    
| [netmaker_docker_os_map](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L50)   | dict   | `{}` |    
| [netmaker_docker_os_map.Fedora](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L51)   | str   | `fedora` |    
| [netmaker_docker_os_map.CentOS](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L52)   | str   | `centos` |    
| [netmaker_docker_os_map.RedHat](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L53)   | str   | `rhel` |    
| [netmaker_docker_os_map.Amazon](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L54)   | str   | `centos` |    
| [netmaker_package_manager](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L56)   | dict   | `{}` |    
| [netmaker_package_manager.dnf](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L57)   | list   | `[]` |    
| [netmaker_package_manager.dnf.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L58)   | str   | `CentOS` |    
| [netmaker_package_manager.dnf.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L59)   | str   | `Fedora` |    
| [netmaker_package_manager.dnf.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L60)   | str   | `RedHat` |    
| [netmaker_package_manager.dnf.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L61)   | str   | `Amazon` |    
| [netmaker_package_manager.pacman](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L62)   | list   | `[]` |    
| [netmaker_package_manager.pacman.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L63)   | str   | `Archlinux` |    
| [netmaker_package_manager.pkgng](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L64)   | list   | `[]` |    
| [netmaker_package_manager.pkgng.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L65)   | str   | `FreeBSD` |    
| [netmaker_package_manager.apk](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L66)   | list   | `[]` |    
| [netmaker_package_manager.apk.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L67)   | str   | `Alpine` |    
| [netmaker_package_manager.apt](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L68)   | list   | `[]` |    
| [netmaker_package_manager.apt.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L69)   | str   | `Debian` |    
| [netmaker_package_manager.apt.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L70)   | str   | `Ubuntu` |    
| [netmaker_package_deps](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L72)   | dict   | `{}` |    
| [netmaker_package_deps.CentOS](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L73)   | list   | `[]` |    
| [netmaker_package_deps.CentOS.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L74)   | str   | `wget` |    
| [netmaker_package_deps.CentOS.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L75)   | str   | `git` |    
| [netmaker_package_deps.CentOS.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L76)   | str   | `wireguard-tools` |    
| [netmaker_package_deps.CentOS.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L77)   | str   | `jq` |    
| [netmaker_package_deps.CentOS.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L78)   | str   | `bind-utils` |    
| [netmaker_package_deps.CentOS.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L79)   | str   | `docker-ce` |    
| [netmaker_package_deps.CentOS.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L80)   | str   | `docker-ce-cli` |    
| [netmaker_package_deps.CentOS.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L81)   | str   | `containerd.io` |    
| [netmaker_package_deps.CentOS.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L82)   | str   | `docker-buildx-plugin` |    
| [netmaker_package_deps.CentOS.9](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L83)   | str   | `docker-compose-plugin` |    
| [netmaker_package_deps.CentOS.10](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L84)   | str   | `grep` |    
| [netmaker_package_deps.CentOS.11](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L85)   | str   | `gawk` |    
| [netmaker_package_deps.Amazon](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L86)   | list   | `[]` |    
| [netmaker_package_deps.Amazon.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L87)   | str   | `git` |    
| [netmaker_package_deps.Amazon.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L88)   | str   | `wireguard-tools` |    
| [netmaker_package_deps.Amazon.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L89)   | str   | `bind-utils` |    
| [netmaker_package_deps.Amazon.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L90)   | str   | `jq` |    
| [netmaker_package_deps.Amazon.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L91)   | str   | `docker` |    
| [netmaker_package_deps.Amazon.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L92)   | str   | `grep` |    
| [netmaker_package_deps.Amazon.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L93)   | str   | `gawk` |    
| [netmaker_package_deps.Fedora](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L94)   | list   | `[]` |    
| [netmaker_package_deps.Fedora.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L95)   | str   | `wget` |    
| [netmaker_package_deps.Fedora.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L96)   | str   | `git` |    
| [netmaker_package_deps.Fedora.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L97)   | str   | `wireguard-tools` |    
| [netmaker_package_deps.Fedora.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L98)   | str   | `bind-utils` |    
| [netmaker_package_deps.Fedora.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L99)   | str   | `jq` |    
| [netmaker_package_deps.Fedora.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L100)   | str   | `docker-ce` |    
| [netmaker_package_deps.Fedora.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L101)   | str   | `docker-ce-cli` |    
| [netmaker_package_deps.Fedora.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L102)   | str   | `containerd.io` |    
| [netmaker_package_deps.Fedora.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L103)   | str   | `docker-buildx-plugin` |    
| [netmaker_package_deps.Fedora.9](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L104)   | str   | `docker-compose-plugin` |    
| [netmaker_package_deps.Fedora.10](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L105)   | str   | `grep` |    
| [netmaker_package_deps.Fedora.11](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L106)   | str   | `gawk` |    
| [netmaker_package_deps.RedHat](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L107)   | list   | `[]` |    
| [netmaker_package_deps.RedHat.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L108)   | str   | `wget` |    
| [netmaker_package_deps.RedHat.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L109)   | str   | `git` |    
| [netmaker_package_deps.RedHat.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L110)   | str   | `wireguard-tools` |    
| [netmaker_package_deps.RedHat.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L111)   | str   | `jq` |    
| [netmaker_package_deps.RedHat.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L112)   | str   | `bind-utils` |    
| [netmaker_package_deps.RedHat.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L113)   | str   | `docker-ce` |    
| [netmaker_package_deps.RedHat.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L114)   | str   | `docker-ce-cli` |    
| [netmaker_package_deps.RedHat.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L115)   | str   | `containerd.io` |    
| [netmaker_package_deps.RedHat.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L116)   | str   | `docker-buildx-plugin` |    
| [netmaker_package_deps.RedHat.9](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L117)   | str   | `docker-compose-plugin` |    
| [netmaker_package_deps.RedHat.10](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L118)   | str   | `grep` |    
| [netmaker_package_deps.RedHat.11](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L119)   | str   | `gawk` |    
| [netmaker_package_deps.Archlinux](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L120)   | list   | `[]` |    
| [netmaker_package_deps.Archlinux.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L121)   | str   | `git` |    
| [netmaker_package_deps.Archlinux.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L122)   | str   | `wireguard-tools` |    
| [netmaker_package_deps.Archlinux.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L123)   | str   | `dnsutils` |    
| [netmaker_package_deps.Archlinux.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L124)   | str   | `jq` |    
| [netmaker_package_deps.Archlinux.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L125)   | str   | `docker.io` |    
| [netmaker_package_deps.Archlinux.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L126)   | str   | `docker-compose` |    
| [netmaker_package_deps.Archlinux.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L127)   | str   | `grep` |    
| [netmaker_package_deps.Archlinux.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L128)   | str   | `gawk` |    
| [netmaker_package_deps.FreeBSD](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L129)   | list   | `[]` |    
| [netmaker_package_deps.FreeBSD.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L130)   | str   | `git` |    
| [netmaker_package_deps.FreeBSD.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L131)   | str   | `wireguard` |    
| [netmaker_package_deps.FreeBSD.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L132)   | str   | `wget` |    
| [netmaker_package_deps.FreeBSD.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L133)   | str   | `jq` |    
| [netmaker_package_deps.FreeBSD.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L134)   | str   | `docker.io` |    
| [netmaker_package_deps.FreeBSD.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L135)   | str   | `docker-compose` |    
| [netmaker_package_deps.FreeBSD.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L136)   | str   | `grep` |    
| [netmaker_package_deps.FreeBSD.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L137)   | str   | `gawk` |    
| [netmaker_package_deps.Alpine](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L138)   | str   | `git, wireguard, jq, docker.io, docker-compose, grep, gawk` |    
| [netmaker_package_deps.Debian](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L139)   | list   | `[]` |    
| [netmaker_package_deps.Debian.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L140)   | str   | `git` |    
| [netmaker_package_deps.Debian.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L141)   | str   | `wireguard-tools` |    
| [netmaker_package_deps.Debian.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L142)   | str   | `dnsutils` |    
| [netmaker_package_deps.Debian.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L143)   | str   | `jq` |    
| [netmaker_package_deps.Debian.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L144)   | str   | `docker-ce` |    
| [netmaker_package_deps.Debian.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L145)   | str   | `docker-ce-cli` |    
| [netmaker_package_deps.Debian.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L146)   | str   | `containerd.io` |    
| [netmaker_package_deps.Debian.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L147)   | str   | `docker-buildx-plugin` |    
| [netmaker_package_deps.Debian.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L148)   | str   | `docker-compose-plugin` |    
| [netmaker_package_deps.Debian.9](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L149)   | str   | `grep` |    
| [netmaker_package_deps.Debian.10](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L150)   | str   | `gawk` |    
| [netmaker_package_deps.Ubuntu](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L151)   | list   | `[]` |    
| [netmaker_package_deps.Ubuntu.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L152)   | str   | `git` |    
| [netmaker_package_deps.Ubuntu.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L153)   | str   | `wireguard-tools` |    
| [netmaker_package_deps.Ubuntu.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L154)   | str   | `dnsutils` |    
| [netmaker_package_deps.Ubuntu.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L155)   | str   | `jq` |    
| [netmaker_package_deps.Ubuntu.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L156)   | str   | `docker-ce` |    
| [netmaker_package_deps.Ubuntu.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L157)   | str   | `docker-ce-cli` |    
| [netmaker_package_deps.Ubuntu.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L158)   | str   | `containerd.io` |    
| [netmaker_package_deps.Ubuntu.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L159)   | str   | `docker-buildx-plugin` |    
| [netmaker_package_deps.Ubuntu.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L160)   | str   | `docker-compose-plugin` |    
| [netmaker_package_deps.Ubuntu.9](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L161)   | str   | `grep` |    
| [netmaker_package_deps.Ubuntu.10](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L162)   | str   | `gawk` |    

# [run](http://example.com/repository/-/tree/main/roles/run)
## run Description:
jeffpullen.netmaker run Role




<details>
<summary><b>🧩 run Argument Specifications in meta/argument_specs</b></summary>

#### Key: main
**Description**: Role description.


  - **my_variable**
    - **Required**: false
    - **Type**: str
    - **Default**: default_value
    - **Description**: A simple string argument for demonstration.
  
  
  



</details>







## Metadata

- **Repository**: [Repository](http://example.com/repository)

- **Documentation**: [Documentation](http://docs.example.com)

- **Homepage**: [Homepage](http://example.com)

- **Issues**: [Issues](http://example.com/issue/tracker)

<!-- DOCSIBLE END -->
