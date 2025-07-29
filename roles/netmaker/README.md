<!-- DOCSIBLE START -->

# 📃 Role overview

## netmaker

```
Role belongs to jeffpullen/netmaker
Namespace - jeffpullen
Collection - netmaker
Version - 1.0.0
Repository - http://example.com/repository
```


Description: Not available.

| Field                | Value           |
|--------------------- |-----------------|
| Readme update        | 29/07/2025 |








### Defaults

**These are static variables with lower priority**

#### File: defaults/main.yml

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [netmaker_base_domain](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L4)   | str |  |    
| [netmaker_nc_version](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L7)   | str | `v1.0.0` |    
| [netmaker_ui_image_tag](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L8)   | str | `v1.0.0` |    
| [netmaker_server_image_tag](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L9)   | str | `v1.0.0` |    
| [netmaker_version](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L11)   | str | `v1.0.0` |    
| [netmaker_caddy_image_tag](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L14)   | str | `2.8.4` |    
| [netmaker_yq_version](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L16)   | str | `v4.31.1` |    
| [netmaker_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L19)   | str | `root` |    
| [netmaker_group](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L20)   | str | `root` |    
| [netmaker_mode](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L21)   | str | `0640` |    
| [netmaker_dir](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L24)   | dict | `{}` |    
| [netmaker_dir.**path**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L25)   | str | `/root/netmaker` |    
| [netmaker_dir.**owner**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L26)   | str | `{{ netmaker_user }}` |    
| [netmaker_dir.**group**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L27)   | str | `{{ netmaker_group }}` |    
| [netmaker_dir.**mode**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L28)   | str | `0750` |    
| [netmaker_config_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L31)   | str | `{{ netmaker_dir['path'] }}/netmaker.env` |    
| [netmaker_caddy_config_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L34)   | str | `{{ netmaker_dir['path'] }}/Caddyfile` |    
| [netmaker_docker_compose_config_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L37)   | str | `{{ netmaker_dir['path'] }}/docker-compose.yml` |    
| [netmaker_docker_compose_override_config_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L40)   | str | `{{ netmaker_dir['path'] }}/docker-compose.override.yml` |    
| [netmaker_domain_type](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L47)   | str | `custom` |    
| [netmaker_server_host](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L51)   | str |  |    
| [netmaker_manage_dns](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L58)   | str | `true` |    
| [netmaker_install_type](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L61)   | str | `ce` |    
| [netmaker_install_core](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L64)   | bool | `True` |    
| [netmaker_install_metrics](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L67)   | bool | `True` |    
| [netmaker_install_prometheus](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L68)   | bool | `True` |    
| [netmaker_install_grafana](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L69)   | bool | `True` |    
| [netmaker_install_caddy](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L70)   | bool | `True` |    
| [netmaker_grafana_admin_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L72)   | str | `admin` |    
| [netmaker_domain_registration_email](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L77)   | str |  |    
| [netmaker_allowed_email_domains](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L80)   | str | `*` |    
| [netmaker_frontend_url](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L83)   | str |  |    
| [netmaker_mq_username](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L90)   | str | `netmaker` |    
| [netmaker_dns_mode](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L99)   | str | `on` |    
| [netmaker_netclient_auto_update](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L100)   | str | `enabled` |    
| [netmaker_api_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L101)   | int | `8081` |    
| [netmaker_cors_allowed_origin](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L102)   | str | `*` |    
| [netmaker_display_keys](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L103)   | str | `on` |    
| [netmaker_database](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L104)   | str | `sqlite` |    
| [netmaker_server_broker_endpoint](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L105)   | str | `ws://mq:1883` |    
| [netmaker_verbosity](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L106)   | int | `1` |    
| [netmaker_debug](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L107)   | str | `off` |    
| [netmaker_rest_backend](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L108)   | str | `on` |    
| [netmaker_disable_remote_ip_check](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L109)   | str | `off` |    
| [netmaker_telemetry](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L110)   | str | `on` |    
| [netmaker_auth_provider](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L111)   | NoneType | `None` |    
| [netmaker_client_id](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L112)   | NoneType | `None` |    
| [netmaker_client_secret](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L113)   | NoneType | `None` |    
| [netmaker_azure_tenant](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L114)   | NoneType | `None` |    
| [netmaker_oidc_issuer](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L115)   | NoneType | `None` |    
| [netmaker_exporter_api_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L116)   | int | `8085` |    
| [netmaker_jwt_validity_duration](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L117)   | int | `43200` |    
| [netmaker_rac_restrict_to_single_network](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L118)   | str | `false` |    
| [netmaker_caching_enabled](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L119)   | str | `true` |    
| [netmaker_endpoint_detection](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L120)   | str | `true` |    
| [netmaker_smtp_host](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L121)   | str | `smtp.gmail.com` |    
| [netmaker_smtp_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L122)   | int | `587` |    
| [netmaker_email_sender_address](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L123)   | NoneType | `None` |    
| [netmaker_email_sender_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L124)   | NoneType | `None` |    
| [netmaker_email_sender_password](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L125)   | NoneType | `None` |    
| [netmaker_repo_base](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L131)   | str | `https://raw.githubusercontent.com/gravitl/netmaker/` |    
| [netmaker_repo_branch](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L132)   | str | `master` |    
| [netmaker_repo](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L133)   | str | `{{ netmaker_repo_base }}/{{ netmaker_repo_branch }}` |    
| [netmaker_configs](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L137)   | list | `[]` |    
| [netmaker_configs.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L154)   | dict | `{}` |    
| [netmaker_configs.0.**name**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L154)   | str | `default_env` |    
| [netmaker_configs.0.**dest**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L155)   | str | `{{ netmaker_dir['path'] }}/netmaker.default.env` |    
| [netmaker_configs.0.**source**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L156)   | str | `{{ netmaker_repo }}/scripts/netmaker.default.env` |    
| [netmaker_configs.0.**pro_only**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L157)   | bool | `False` |    
| [netmaker_configs.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L158)   | dict | `{}` |    
| [netmaker_configs.1.**name**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L158)   | str | `mosquitto_conf` |    
| [netmaker_configs.1.**dest**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L159)   | str | `{{ netmaker_dir['path'] }}/mosquitto.conf` |    
| [netmaker_configs.1.**source**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L160)   | str | `{{ netmaker_repo }}/docker/mosquitto.conf` |    
| [netmaker_configs.1.**pro_only**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L161)   | bool | `False` |    
| [netmaker_configs.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L162)   | dict | `{}` |    
| [netmaker_configs.2.**name**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L162)   | str | `wait_sh` |    
| [netmaker_configs.2.**dest**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L163)   | str | `{{ netmaker_dir['path'] }}/wait.sh` |    
| [netmaker_configs.2.**source**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L164)   | str | `{{ netmaker_repo }}/docker/wait.sh` |    
| [netmaker_configs.2.**mode**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L165)   | str | `0750` |    
| [netmaker_configs.2.**pro_only**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L166)   | bool | `False` |    
| [netmaker_verify_host_requirements](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L169)   | bool | `True` |    
| [netmaker_install_system_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L170)   | bool | `True` |    
| [netmaker_install_yq_binary](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L171)   | bool | `True` |    
| [netmaker_install_netmaker](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L172)   | bool | `True` |    
| [netmaker_install_netclient](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L173)   | bool | `True` |    
| [netmaker_extra_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L177)   | list | `[]` |    
| [netmaker_server_firewall_rules](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L179)   | list | `[]` |    
| [netmaker_server_firewall_rules.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L180)   | dict | `{}` |    
| [netmaker_server_firewall_rules.0.**comment**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L180)   | str | `Allow HTTPS traffic for secure web connections (Caddy, Dashboard, REST API)` |    
| [netmaker_server_firewall_rules.0.**proto**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L182)   | str | `tcp` |    
| [netmaker_server_firewall_rules.0.**port**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L183)   | int | `443` |    
| [netmaker_server_firewall_rules.0.**rule**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L184)   | str | `allow` |    
| [netmaker_server_firewall_rules.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L185)   | dict | `{}` |    
| [netmaker_server_firewall_rules.1.**comment**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L185)   | str | `Allow HTTP traffic for Caddy, which uses port 80 to generate SSL/TLS certificates automatically` |    
| [netmaker_server_firewall_rules.1.**proto**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L187)   | str | `tcp` |    
| [netmaker_server_firewall_rules.1.**port**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L188)   | int | `80` |    
| [netmaker_server_firewall_rules.1.**rule**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L189)   | str | `allow` |    
| [netmaker_server_firewall_rules.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L190)   | dict | `{}` |    
| [netmaker_server_firewall_rules.2.**comment**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L190)   | str | `Allow WireGuard VPN traffic on UDP port 51821 for secure peer communication` |    
| [netmaker_server_firewall_rules.2.**proto**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L192)   | str | `udp` |    
| [netmaker_server_firewall_rules.2.**port**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L193)   | int | `51821` |    
| [netmaker_server_firewall_rules.2.**rule**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L194)   | str | `allow` |    
| [netmaker_server_firewall_rules.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L195)   | dict | `{}` |    
| [netmaker_server_firewall_rules.3.**comment**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L195)   | str | `Allow WireGuard VPN traffic on UDP port 51821 for secure peer communication` |    
| [netmaker_server_firewall_rules.3.**proto**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L197)   | str | `udp` |    
| [netmaker_server_firewall_rules.3.**port**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L198)   | int | `443` |    
| [netmaker_server_firewall_rules.3.**rule**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L199)   | str | `allow` |    
| [netmaker_server_firewall_rules.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L200)   | dict | `{}` |    
| [netmaker_server_firewall_rules.4.**comment**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L200)   | str | `Only log blocked connections` |    
| [netmaker_server_firewall_rules.4.**logging**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L201)   | str | `low` |    


### Vars

**These are variables with higher priority**
#### File: vars/main.yml

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [netmaker_yq_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L4)   | str | `https://github.com/mikefarah/yq/releases/download` |    
| [netmaker_yq_dest](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L5)   | str | `/usr/bin/yq` |    
| [netmaker_package_state](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L8)   | str | `present` |    
| [netmaker_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L9)   | str | `https://github.com/gravitl/netmaker/releases/download` |    
| [netmaker_nmctl_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L10)   | str | `/usr/bin/nmctl` |    
| [netmaker_nc_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L11)   | str | `https://github.com/gravitl/netclient/releases/download` |    
| [netmaker_nc_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L12)   | str | `{{ netmaker_dir['path'] }}/netclient` |    
| [netmaker_ansible_extra_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L15)   | dict | `{}` |    
| [netmaker_ansible_extra_packages.**noble**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L16)   | list | `[]` |    
| [netmaker_ansible_extra_packages.noble.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L17)   | str | `python3-packaging` |    
| [netmaker_ansible_extra_packages.noble.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L18)   | str | `which` |    
| [netmaker_ansible_extra_packages.**bookworm**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L19)   | list | `[]` |    
| [netmaker_ansible_extra_packages.bookworm.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L20)   | str | `python3-packaging` |    
| [netmaker_ansible_extra_packages.bookworm.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L21)   | str | `which` |    
| [netmaker_ansible_extra_packages.**bullseye**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L22)   | list | `[]` |    
| [netmaker_ansible_extra_packages.bullseye.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L23)   | str | `python3-packaging` |    
| [netmaker_ansible_extra_packages.bullseye.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L25)   | str | `debianutils` |    
| [netmaker_ansible_extra_packages.**CentOS**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L26)   | list | `[]` |    
| [netmaker_ansible_extra_packages.CentOS.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L27)   | str | `dnf-plugins-core` |    
| [netmaker_ansible_extra_packages.CentOS.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L28)   | str | `which` |    
| [netmaker_ansible_extra_packages.**Fedora**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L29)   | list | `[]` |    
| [netmaker_ansible_extra_packages.Fedora.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L30)   | str | `dnf-plugins-core` |    
| [netmaker_ansible_extra_packages.Fedora.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L31)   | str | `which` |    
| [netmaker_ansible_extra_packages.**RedHat**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L32)   | list | `[]` |    
| [netmaker_ansible_extra_packages.RedHat.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L33)   | str | `dnf-plugins-core` |    
| [netmaker_ansible_extra_packages.RedHat.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L34)   | str | `which` |    
| [netmaker_ansible_extra_packages.**Amazon**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L35)   | list | `[]` |    
| [netmaker_ansible_extra_packages.Amazon.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L36)   | str | `dnf-plugins-core` |    
| [netmaker_ansible_extra_packages.Amazon.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L37)   | str | `which` |    
| [netmaker_supported_os](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L39)   | list | `[]` |    
| [netmaker_supported_os.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L40)   | str | `CentOS` |    
| [netmaker_supported_os.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L41)   | str | `Fedora` |    
| [netmaker_supported_os.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L42)   | str | `RedHat` |    
| [netmaker_supported_os.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L43)   | str | `Amazon` |    
| [netmaker_supported_os.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L44)   | str | `Archlinux` |    
| [netmaker_supported_os.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L45)   | str | `FreeBSD` |    
| [netmaker_supported_os.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L46)   | str | `Alpine` |    
| [netmaker_supported_os.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L47)   | str | `Debian` |    
| [netmaker_supported_os.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L48)   | str | `Ubuntu` |    
| [netmaker_docker_os_map](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L50)   | dict | `{}` |    
| [netmaker_docker_os_map.**Fedora**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L51)   | str | `fedora` |    
| [netmaker_docker_os_map.**CentOS**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L52)   | str | `centos` |    
| [netmaker_docker_os_map.**RedHat**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L53)   | str | `rhel` |    
| [netmaker_docker_os_map.**Amazon**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L54)   | str | `centos` |    
| [netmaker_package_manager](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L56)   | dict | `{}` |    
| [netmaker_package_manager.**dnf**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L57)   | list | `[]` |    
| [netmaker_package_manager.dnf.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L58)   | str | `CentOS` |    
| [netmaker_package_manager.dnf.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L59)   | str | `Fedora` |    
| [netmaker_package_manager.dnf.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L60)   | str | `RedHat` |    
| [netmaker_package_manager.dnf.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L61)   | str | `Amazon` |    
| [netmaker_package_manager.**pacman**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L62)   | list | `[]` |    
| [netmaker_package_manager.pacman.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L63)   | str | `Archlinux` |    
| [netmaker_package_manager.**pkgng**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L64)   | list | `[]` |    
| [netmaker_package_manager.pkgng.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L65)   | str | `FreeBSD` |    
| [netmaker_package_manager.**apk**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L66)   | list | `[]` |    
| [netmaker_package_manager.apk.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L67)   | str | `Alpine` |    
| [netmaker_package_manager.**apt**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L68)   | list | `[]` |    
| [netmaker_package_manager.apt.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L69)   | str | `Debian` |    
| [netmaker_package_manager.apt.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L70)   | str | `Ubuntu` |    
| [netmaker_package_deps](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L72)   | dict | `{}` |    
| [netmaker_package_deps.**CentOS**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L73)   | list | `[]` |    
| [netmaker_package_deps.CentOS.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L74)   | str | `wget` |    
| [netmaker_package_deps.CentOS.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L75)   | str | `git` |    
| [netmaker_package_deps.CentOS.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L76)   | str | `wireguard-tools` |    
| [netmaker_package_deps.CentOS.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L77)   | str | `jq` |    
| [netmaker_package_deps.CentOS.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L78)   | str | `bind-utils` |    
| [netmaker_package_deps.CentOS.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L79)   | str | `docker-ce` |    
| [netmaker_package_deps.CentOS.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L80)   | str | `docker-ce-cli` |    
| [netmaker_package_deps.CentOS.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L81)   | str | `containerd.io` |    
| [netmaker_package_deps.CentOS.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L82)   | str | `docker-buildx-plugin` |    
| [netmaker_package_deps.CentOS.**9**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L83)   | str | `docker-compose-plugin` |    
| [netmaker_package_deps.CentOS.**10**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L84)   | str | `grep` |    
| [netmaker_package_deps.CentOS.**11**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L85)   | str | `gawk` |    
| [netmaker_package_deps.**Amazon**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L86)   | list | `[]` |    
| [netmaker_package_deps.Amazon.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L87)   | str | `git` |    
| [netmaker_package_deps.Amazon.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L88)   | str | `wireguard-tools` |    
| [netmaker_package_deps.Amazon.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L89)   | str | `bind-utils` |    
| [netmaker_package_deps.Amazon.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L90)   | str | `jq` |    
| [netmaker_package_deps.Amazon.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L91)   | str | `docker` |    
| [netmaker_package_deps.Amazon.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L92)   | str | `grep` |    
| [netmaker_package_deps.Amazon.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L93)   | str | `gawk` |    
| [netmaker_package_deps.**Fedora**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L94)   | list | `[]` |    
| [netmaker_package_deps.Fedora.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L95)   | str | `wget` |    
| [netmaker_package_deps.Fedora.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L96)   | str | `git` |    
| [netmaker_package_deps.Fedora.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L97)   | str | `wireguard-tools` |    
| [netmaker_package_deps.Fedora.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L98)   | str | `bind-utils` |    
| [netmaker_package_deps.Fedora.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L99)   | str | `jq` |    
| [netmaker_package_deps.Fedora.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L100)   | str | `docker-ce` |    
| [netmaker_package_deps.Fedora.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L101)   | str | `docker-ce-cli` |    
| [netmaker_package_deps.Fedora.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L102)   | str | `containerd.io` |    
| [netmaker_package_deps.Fedora.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L103)   | str | `docker-buildx-plugin` |    
| [netmaker_package_deps.Fedora.**9**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L104)   | str | `docker-compose-plugin` |    
| [netmaker_package_deps.Fedora.**10**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L105)   | str | `grep` |    
| [netmaker_package_deps.Fedora.**11**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L106)   | str | `gawk` |    
| [netmaker_package_deps.**RedHat**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L107)   | list | `[]` |    
| [netmaker_package_deps.RedHat.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L108)   | str | `wget` |    
| [netmaker_package_deps.RedHat.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L109)   | str | `git` |    
| [netmaker_package_deps.RedHat.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L110)   | str | `wireguard-tools` |    
| [netmaker_package_deps.RedHat.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L111)   | str | `jq` |    
| [netmaker_package_deps.RedHat.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L112)   | str | `bind-utils` |    
| [netmaker_package_deps.RedHat.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L113)   | str | `docker-ce` |    
| [netmaker_package_deps.RedHat.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L114)   | str | `docker-ce-cli` |    
| [netmaker_package_deps.RedHat.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L115)   | str | `containerd.io` |    
| [netmaker_package_deps.RedHat.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L116)   | str | `docker-buildx-plugin` |    
| [netmaker_package_deps.RedHat.**9**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L117)   | str | `docker-compose-plugin` |    
| [netmaker_package_deps.RedHat.**10**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L118)   | str | `grep` |    
| [netmaker_package_deps.RedHat.**11**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L119)   | str | `gawk` |    
| [netmaker_package_deps.**Archlinux**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L120)   | list | `[]` |    
| [netmaker_package_deps.Archlinux.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L121)   | str | `git` |    
| [netmaker_package_deps.Archlinux.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L122)   | str | `wireguard-tools` |    
| [netmaker_package_deps.Archlinux.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L123)   | str | `dnsutils` |    
| [netmaker_package_deps.Archlinux.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L124)   | str | `jq` |    
| [netmaker_package_deps.Archlinux.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L125)   | str | `docker.io` |    
| [netmaker_package_deps.Archlinux.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L126)   | str | `docker-compose` |    
| [netmaker_package_deps.Archlinux.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L127)   | str | `grep` |    
| [netmaker_package_deps.Archlinux.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L128)   | str | `gawk` |    
| [netmaker_package_deps.**FreeBSD**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L129)   | list | `[]` |    
| [netmaker_package_deps.FreeBSD.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L130)   | str | `git` |    
| [netmaker_package_deps.FreeBSD.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L131)   | str | `wireguard` |    
| [netmaker_package_deps.FreeBSD.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L132)   | str | `wget` |    
| [netmaker_package_deps.FreeBSD.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L133)   | str | `jq` |    
| [netmaker_package_deps.FreeBSD.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L134)   | str | `docker.io` |    
| [netmaker_package_deps.FreeBSD.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L135)   | str | `docker-compose` |    
| [netmaker_package_deps.FreeBSD.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L136)   | str | `grep` |    
| [netmaker_package_deps.FreeBSD.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L137)   | str | `gawk` |    
| [netmaker_package_deps.**Alpine**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L138)   | str | `git, wireguard, jq, docker.io, docker-compose, grep, gawk` |    
| [netmaker_package_deps.**Debian**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L139)   | list | `[]` |    
| [netmaker_package_deps.Debian.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L140)   | str | `git` |    
| [netmaker_package_deps.Debian.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L141)   | str | `wireguard-tools` |    
| [netmaker_package_deps.Debian.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L142)   | str | `dnsutils` |    
| [netmaker_package_deps.Debian.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L143)   | str | `jq` |    
| [netmaker_package_deps.Debian.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L144)   | str | `docker-ce` |    
| [netmaker_package_deps.Debian.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L145)   | str | `docker-ce-cli` |    
| [netmaker_package_deps.Debian.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L146)   | str | `containerd.io` |    
| [netmaker_package_deps.Debian.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L147)   | str | `docker-buildx-plugin` |    
| [netmaker_package_deps.Debian.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L148)   | str | `docker-compose-plugin` |    
| [netmaker_package_deps.Debian.**9**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L149)   | str | `grep` |    
| [netmaker_package_deps.Debian.**10**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L150)   | str | `gawk` |    
| [netmaker_package_deps.**Ubuntu**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L151)   | list | `[]` |    
| [netmaker_package_deps.Ubuntu.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L152)   | str | `git` |    
| [netmaker_package_deps.Ubuntu.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L153)   | str | `wireguard-tools` |    
| [netmaker_package_deps.Ubuntu.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L154)   | str | `dnsutils` |    
| [netmaker_package_deps.Ubuntu.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L155)   | str | `jq` |    
| [netmaker_package_deps.Ubuntu.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L156)   | str | `docker-ce` |    
| [netmaker_package_deps.Ubuntu.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L157)   | str | `docker-ce-cli` |    
| [netmaker_package_deps.Ubuntu.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L158)   | str | `containerd.io` |    
| [netmaker_package_deps.Ubuntu.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L159)   | str | `docker-buildx-plugin` |    
| [netmaker_package_deps.Ubuntu.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L160)   | str | `docker-compose-plugin` |    
| [netmaker_package_deps.Ubuntu.**9**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L161)   | str | `grep` |    
| [netmaker_package_deps.Ubuntu.**10**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L162)   | str | `gawk` |    


### Tasks


#### File: tasks/apt.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ Apt ¦ Install extra packages (apt) | ansible.builtin.apt | True |
| Netmaker ¦ Apt ¦ Install ansible extra packages (apt) | ansible.builtin.apt | True |
| Netmaker ¦ Apt ¦ Install base packages | ansible.builtin.apt | False |
| Netmaker ¦ Apt ¦ Ensure keyring directory exists | ansible.builtin.file | False |
| Netmaker ¦ Apt ¦ Add Docker keyring | ansible.builtin.get_url | False |
| Netmaker ¦ Apt ¦ Add Docker repository | ansible.builtin.apt_repository | False |
| Netmaker ¦ Apt ¦ Install netmaker dependencies (apt) | ansible.builtin.apt | False |

#### File: tasks/configure_netclient.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ configure_netclient ¦ Read node ID | ansible.builtin.command | False |
| Netmaker ¦ configure_netclient ¦ Debug netclient node id | ansible.builtin.set_fact | False |
| Netmaker ¦ configure_netclient ¦ Read host ID | ansible.builtin.command | False |
| Netmaker ¦ configure_netclient ¦ Debug netclient host id | ansible.builtin.set_fact | False |
| Netmaker ¦ configure_netclient ¦ Check if host is default | ansible.builtin.command | False |
| Netmaker ¦ configure_netclient ¦ Set as default host | ansible.builtin.command | True |
| Netmaker ¦ configure_netclient ¦ Pause for 5 seconds to build app cache | ansible.builtin.pause | True |
| Netmaker ¦ configure_netclient ¦ Create remote access gateway | ansible.builtin.command | False |
| Netmaker ¦ configure_netclient ¦ Configure failover (pro only) | ansible.builtin.uri | True |

#### File: tasks/dl_netmaker_configs.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ dl_netmaker_configs ¦ Create netmaker directory | ansible.builtin.file | False |
| Netmaker ¦ dl_netmaker_configs ¦ Download configs {{ __netmaker_dl_config['name'] ¦ default('') }} | ansible.builtin.get_url | True |
| Netmaker ¦ dl_netmaker_configs ¦ Download pro only configs {{ __netmaker_dl_config['name'] ¦ default('') }} | ansible.builtin.get_url | True |
| Netmaker ¦ dl_netmaker_configs ¦ Link .env to user config | ansible.builtin.file | False |

#### File: tasks/dnf.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ Dnf ¦ Install extra packages (dnf) | ansible.builtin.dnf | True |
| Netmaker ¦ Dnf ¦ Install extra ansible packages (dnf) | ansible.builtin.dnf | True |
| Netmaker ¦ Dnf ¦ Install docker repository (dnf) | ansible.builtin.yum_repository | False |
| Netmaker ¦ Dnf ¦ Fix releasever variable in repo for Amazonlinux | ansible.builtin.replace | True |
| Netmaker ¦ Dnf ¦ Install system dependencies (dnf) | ansible.builtin.dnf | True |

#### File: tasks/docker.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ Docker ¦ Start and enable docker | ansible.builtin.systemd | True |
| Netmaker ¦ docker ¦ Docker compose up | community.docker.docker_compose_v2 | False |
| Netmaker ¦ docker ¦ Debug docker compose up | ansible.builtin.debug | False |
| Netmaker ¦ docker ¦ Wait for certificates to be valid | ansible.builtin.uri | False |
| Netmaker ¦ docker ¦ debug wait test | ansible.builtin.debug | False |

#### File: tasks/enrollment_key_list.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ setup_mesh ¦ List enrollment keys | ansible.builtin.uri | False |
| Netmaker ¦ setup_mesh ¦ Store entitlement key data as variable | ansible.builtin.set_fact | False |
| Netmaker ¦ setup_mesh ¦ Debug enrollment keys | ansible.builtin.debug | False |

#### File: tasks/facts.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ facts ¦ Generate API password when not set | ansible.builtin.set_fact | True |
| Netmaker ¦ facts ¦ Generate MQ password when not set | ansible.builtin.set_fact | True |
| Netmaker ¦ facts ¦ Generate grafana password when not set | ansible.builtin.set_fact | True |
| Netmaker ¦ facts ¦ Debug API password | ansible.builtin.debug | False |
| Netmaker ¦ facts ¦ Debug MQ password | ansible.builtin.debug | False |
| Netmaker ¦ facts ¦ Debug default ip address | ansible.builtin.debug | False |
| Netmaker ¦ facts ¦ Debug all ip addresses | ansible.builtin.debug | False |
| Netmaker ¦ facts ¦ Debug default ipv6 address | ansible.builtin.debug | False |
| Netmaker ¦ facts ¦ Get IPV4 address | ansible.builtin.uri | False |
| Netmaker ¦ facts ¦ Extract IPV4 address | ansible.builtin.set_fact | False |
| Netmaker ¦ facts ¦ Debug public IPV4 address | ansible.builtin.debug | True |
| Netmaker ¦ facts ¦ Find public IPV6 address | block | True |
| Netmaker ¦ facts ¦ Get IPV6 address | ansible.builtin.uri | False |
| Netmaker ¦ facts ¦ Extract IPV4 address | ansible.builtin.set_fact | False |
| Netmaker ¦ facts ¦ Debug public IPV6 address | ansible.builtin.debug | False |

#### File: tasks/load_envs.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ load_envs ¦ Load netmaker.default.env into register | ansible.builtin.slurp | False |
| Netmaker ¦ load_envs ¦ Load default variables from netmaker.default.env | ansible.builtin.set_fact | False |
| Netmaker ¦ load_envs ¦ Print default env variables | ansible.builtin.debug | False |
| Netmaker ¦ load_envs ¦ Apply defaults to system config | ansible.builtin.set_fact | True |
| Netmaker ¦ load_envs ¦ Save env variables | ansible.builtin.include_tasks | False |
| Netmaker ¦ load_envs ¦ Save env variables (professional version only) | ansible.builtin.include_tasks | True |
| Netmaker ¦ load_envs ¦ Update netmaker.env file | ansible.builtin.template | False |
| Netmaker ¦ load_envs ¦ Update Caddyfile file | ansible.builtin.template | False |
| Netmaker ¦ load_envs ¦ Update docker-compose.yml file | ansible.builtin.template | False |
| Netmaker ¦ load_envs ¦ Update docker-compose.override.yml file | ansible.builtin.template | False |

#### File: tasks/main.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ Main ¦ Debug ansible_facts | ansible.builtin.debug | False |
| Netmaker ¦ Main ¦ Verify host requirements | block | True |
| Netmaker ¦ Main ¦ Verify that host is running supported operating system | ansible.builtin.assert | False |
| Netmaker ¦ Main ¦ Verify that host is running support architecture | ansible.builtin.assert | False |
| Netmaker ¦ Main ¦ Set architecture specific variables | ansible.builtin.set_fact | False |
| Netmaker ¦ Main ¦ Debug system variables | ansible.builtin.debug | False |
| Netmaker ¦ Main ¦ Install system packages | block | True |
| Netmaker ¦ Main ¦ Set architecture specific packages | ansible.builtin.set_fact | False |
| Netmaker ¦ Main ¦ Install system packages for Red Hat based systems | ansible.builtin.include_tasks | True |
| Netmaker ¦ Main ¦ Install system packages for Debian based systems | ansible.builtin.include_tasks | True |
| Netmaker ¦ Main ¦ Install system packages for other systems | ansible.builtin.include_tasks | True |
| Netmaker ¦ Main ¦ Install yq binary | ansible.builtin.include_tasks | True |
| Netmaker ¦ Main ¦ Set facts for install | ansible.builtin.include_tasks | False |
| Netmaker ¦ Main ¦ Install netmaker configurations | ansible.builtin.include_tasks | False |
| Netmaker ¦ Main ¦ Update env variable content | ansible.builtin.include_tasks | False |
| Netmaker ¦ Main ¦ Start Netmaker docker compose | ansible.builtin.include_tasks | False |
| Netmaker ¦ Main ¦ Install Netmaker Client | ansible.builtin.include_tasks | True |
| Netmaker ¦ Main ¦ Setup mesh | ansible.builtin.include_tasks | True |
| Netmaker ¦ Main ¦ Install Netclient | ansible.builtin.include_tasks | True |
| Netmaker ¦ Main ¦ Configure Netclient | ansible.builtin.include_tasks | True |

#### File: tasks/save_config.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ save_config ¦ debug test | ansible.builtin.debug | False |
| Netmaker ¦ save_config ¦ Apply env customization | ansible.builtin.set_fact | False |
| Netmaker ¦ load_envs ¦ Print default env variables | ansible.builtin.debug | False |

#### File: tasks/setup_mesh.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ setup_mesh ¦ Create netmaker network 1 | ansible.builtin.debug | False |
| Netmaker ¦ setup_mesh ¦ Create netmaker network | ansible.builtin.uri | True |
| Netmaker ¦ setup_mesh ¦ Debug network create | ansible.builtin.debug | True |
| Netmaker ¦ setup_mesh ¦ Gather enrollment keys | ansible.builtin.include_tasks | False |
| Netmaker ¦ setup_mesh ¦ Create netmaker entitlement key | ansible.builtin.uri | False |
| Netmaker ¦ setup_mesh ¦ Debug enrollment keys | ansible.builtin.debug | False |
| Netmaker ¦ setup_mesh ¦ Update enrollment key list | ansible.builtin.include_tasks | True |
| Netmaker ¦ setup_mesh ¦ Store default enrollment token | ansible.builtin.set_fact | False |
| Netmaker ¦ setup_mesh ¦ Print default enrollment token | ansible.builtin.debug | False |

#### File: tasks/setup_netclient.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ setup_netclient ¦ Download Netclient | ansible.builtin.get_url | False |
| Netmaker ¦ setup_netclient ¦ Install and configure Netclient | block | False |
| Netmaker ¦ setup_netclient ¦ Run netclient install | ansible.builtin.command | False |
| Netmaker ¦ setup_netclient ¦ Netclient join | ansible.builtin.command | False |
| Netmaker ¦ setup_netclient ¦ Netclient join wait to complete | ansible.builtin.wait_for | False |

#### File: tasks/setup_nmctl.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ setup_nmctl ¦ Download Netmaker client | ansible.builtin.get_url | False |
| Netmaker ¦ setup_nmctl ¦ Create ~/.netmaker directory | ansible.builtin.file | False |
| Netmaker ¦ setup_nmctl ¦ Configure Netmaker cli config file | ansible.builtin.template | False |
| Netmaker ¦ setup_nmctl ¦ Test authorization | ansible.builtin.command | False |
| Netmaker ¦ setup_nmctl ¦ Test authorization debug | ansible.builtin.set_fact | False |
| Netmaker ¦ setup_mesh ¦ Create netmaker network 1 | ansible.builtin.debug | False |

#### File: tasks/system_deps.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ system_deps ¦ pkgng | block | True |
| Netmaker ¦ system_deps ¦ Install extra packages (pkgng) | community.general.pkgng | True |
| Netmaker ¦ system_deps ¦ Install system dependencies (pkgng) | community.general.pkgng | False |
| Netmaker ¦ system_deps ¦ pacman | block | True |
| Netmaker ¦ system_deps ¦ Install system dependencies (pacman) | community.general.pacman | True |
| Netmaker ¦ system_deps ¦ Install system dependencies (pacman) | community.general.pacman | False |
| Netmaker ¦ system_deps ¦ apk | block | True |
| Netmaker ¦ system_deps ¦ Install system dependencies (apk) | community.general.apk | True |
| Netmaker ¦ system_deps ¦ Install system dependencies (apk) | community.general.apk | False |

#### File: tasks/yq.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ yq ¦ Check if yq in path | ansible.builtin.command | False |
| Netmaker ¦ yq ¦ Download yq release | ansible.builtin.get_url | True |


## Task Flow Graphs



### Graph for configure_netclient.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___configure_netclient___Read_node_ID0[netmaker   configure netclient   read node id]:::task
  Netmaker___configure_netclient___Read_node_ID0-->|Task| Netmaker___configure_netclient___Debug_netclient_node_id1[netmaker   configure netclient   debug netclient<br>node id]:::task
  Netmaker___configure_netclient___Debug_netclient_node_id1-->|Task| Netmaker___configure_netclient___Read_host_ID2[netmaker   configure netclient   read host id]:::task
  Netmaker___configure_netclient___Read_host_ID2-->|Task| Netmaker___configure_netclient___Debug_netclient_host_id3[netmaker   configure netclient   debug netclient<br>host id]:::task
  Netmaker___configure_netclient___Debug_netclient_host_id3-->|Task| Netmaker___configure_netclient___Check_if_host_is_default4[netmaker   configure netclient   check if host is<br>default]:::task
  Netmaker___configure_netclient___Check_if_host_is_default4-->|Task| Netmaker___configure_netclient___Set_as_default_host5[netmaker   configure netclient   set as default<br>host<br>When: **not     netmaker netclient host default check <br>stdout     default false    bool**]:::task
  Netmaker___configure_netclient___Set_as_default_host5-->|Task| Netmaker___configure_netclient___Pause_for_5_seconds_to_build_app_cache6[netmaker   configure netclient   pause for 5<br>seconds to build app cache<br>When: **not     netmaker netclient host default check  <br>default false    bool**]:::task
  Netmaker___configure_netclient___Pause_for_5_seconds_to_build_app_cache6-->|Task| Netmaker___configure_netclient___Create_remote_access_gateway7[netmaker   configure netclient   create remote<br>access gateway]:::task
  Netmaker___configure_netclient___Create_remote_access_gateway7-->|Task| Netmaker___configure_netclient___Configure_failover__pro_only_8[netmaker   configure netclient   configure<br>failover  pro only <br>When: **netmaker install type     pro**]:::task
  Netmaker___configure_netclient___Configure_failover__pro_only_8-->End
```


### Graph for save_config.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___save_config___debug_test0[netmaker   save config   debug test]:::task
  Netmaker___save_config___debug_test0-->|Task| Netmaker___save_config___Apply_env_customization1[netmaker   save config   apply env customization]:::task
  Netmaker___save_config___Apply_env_customization1-->|Task| Netmaker___load_envs___Print_default_env_variables2[netmaker   load envs   print default env variables]:::task
  Netmaker___load_envs___Print_default_env_variables2-->End
```


### Graph for dl_netmaker_configs.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___dl_netmaker_configs___Create_netmaker_directory0[netmaker   dl netmaker configs   create netmaker<br>directory]:::task
  Netmaker___dl_netmaker_configs___Create_netmaker_directory0-->|Task| Netmaker___dl_netmaker_configs___Download_configs______netmaker_dl_config__name_____default_______1[netmaker   dl netmaker configs   download configs <br>    netmaker dl config  name     default       <br>When: **not   netmaker dl config  pro only**]:::task
  Netmaker___dl_netmaker_configs___Download_configs______netmaker_dl_config__name_____default_______1-->|Task| Netmaker___dl_netmaker_configs___Download_pro_only_configs______netmaker_dl_config__name_____default_______2[netmaker   dl netmaker configs   download pro only<br>configs      netmaker dl config  name     default <br>     <br>When: **netmaker install type     pro  and   netmaker dl<br>config  pro only**]:::task
  Netmaker___dl_netmaker_configs___Download_pro_only_configs______netmaker_dl_config__name_____default_______2-->|Task| Netmaker___dl_netmaker_configs___Link__env_to_user_config3[netmaker   dl netmaker configs   link  env to user<br>config]:::task
  Netmaker___dl_netmaker_configs___Link__env_to_user_config3-->End
```


### Graph for load_envs.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___load_envs___Load_netmaker_default_env_into_register0[netmaker   load envs   load netmaker default env<br>into register]:::task
  Netmaker___load_envs___Load_netmaker_default_env_into_register0-->|Task| Netmaker___load_envs___Load_default_variables_from_netmaker_default_env1[netmaker   load envs   load default variables from<br>netmaker default env]:::task
  Netmaker___load_envs___Load_default_variables_from_netmaker_default_env1-->|Task| Netmaker___load_envs___Print_default_env_variables2[netmaker   load envs   print default env variables]:::task
  Netmaker___load_envs___Print_default_env_variables2-->|Task| Netmaker___load_envs___Apply_defaults_to_system_config3[netmaker   load envs   apply defaults to system<br>config<br>When: **netmaker env vars is not defined**]:::task
  Netmaker___load_envs___Apply_defaults_to_system_config3-->|Include task| Netmaker___load_envs___Save_env_variables_save_config_yml_4[netmaker   load envs   save env variables<br>include_task: save config yml]:::includeTasks
  Netmaker___load_envs___Save_env_variables_save_config_yml_4-->|Include task| Netmaker___load_envs___Save_env_variables__professional_version_only__save_config_yml_5[netmaker   load envs   save env variables <br>professional version only <br>When: **netmaker install type     pro**<br>include_task: save config yml]:::includeTasks
  Netmaker___load_envs___Save_env_variables__professional_version_only__save_config_yml_5-->|Task| Netmaker___load_envs___Update_netmaker_env_file6[netmaker   load envs   update netmaker env file]:::task
  Netmaker___load_envs___Update_netmaker_env_file6-->|Task| Netmaker___load_envs___Update_Caddyfile_file7[netmaker   load envs   update caddyfile file]:::task
  Netmaker___load_envs___Update_Caddyfile_file7-->|Task| Netmaker___load_envs___Update_docker_compose_yml_file8[netmaker   load envs   update docker compose yml<br>file]:::task
  Netmaker___load_envs___Update_docker_compose_yml_file8-->|Task| Netmaker___load_envs___Update_docker_compose_override_yml_file9[netmaker   load envs   update docker compose<br>override yml file]:::task
  Netmaker___load_envs___Update_docker_compose_override_yml_file9-->End
```


### Graph for setup_netclient.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___setup_netclient___Download_Netclient0[netmaker   setup netclient   download netclient]:::task
  Netmaker___setup_netclient___Download_Netclient0-->|Block Start| Netmaker___setup_netclient___Install_and_configure_Netclient1_block_start_0[[netmaker   setup netclient   install and configure<br>netclient]]:::block
  Netmaker___setup_netclient___Install_and_configure_Netclient1_block_start_0-->|Task| Netmaker___setup_netclient___Run_netclient_install0[netmaker   setup netclient   run netclient install]:::task
  Netmaker___setup_netclient___Run_netclient_install0-->|Task| Netmaker___setup_netclient___Netclient_join1[netmaker   setup netclient   netclient join]:::task
  Netmaker___setup_netclient___Netclient_join1-->|Task| Netmaker___setup_netclient___Netclient_join_wait_to_complete2[netmaker   setup netclient   netclient join wait<br>to complete]:::task
  Netmaker___setup_netclient___Netclient_join_wait_to_complete2-.->|End of Block| Netmaker___setup_netclient___Install_and_configure_Netclient1_block_start_0
  Netmaker___setup_netclient___Netclient_join_wait_to_complete2-->End
```


### Graph for setup_mesh.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___setup_mesh___Create_netmaker_network_10[netmaker   setup mesh   create netmaker network 1]:::task
  Netmaker___setup_mesh___Create_netmaker_network_10-->|Task| Netmaker___setup_mesh___Create_netmaker_network1[netmaker   setup mesh   create netmaker network<br>When: **netmaker network list   selectattr  netid   <br>equalto    netmaker     length    1**]:::task
  Netmaker___setup_mesh___Create_netmaker_network1-->|Task| Netmaker___setup_mesh___Debug_network_create2[netmaker   setup mesh   debug network create<br>When: **not   netmaker setup mesh create  skipped**]:::task
  Netmaker___setup_mesh___Debug_network_create2-->|Include task| Netmaker___setup_mesh___Gather_enrollment_keys_enrollment_key_list_yml_3[netmaker   setup mesh   gather enrollment keys<br>include_task: enrollment key list yml]:::includeTasks
  Netmaker___setup_mesh___Gather_enrollment_keys_enrollment_key_list_yml_3-->|Task| Netmaker___setup_mesh___Create_netmaker_entitlement_key4[netmaker   setup mesh   create netmaker<br>entitlement key]:::task
  Netmaker___setup_mesh___Create_netmaker_entitlement_key4-->|Task| Netmaker___setup_mesh___Debug_enrollment_keys5[netmaker   setup mesh   debug enrollment keys]:::task
  Netmaker___setup_mesh___Debug_enrollment_keys5-->|Include task| Netmaker___setup_mesh___Update_enrollment_key_list_enrollment_key_list_yml_6[netmaker   setup mesh   update enrollment key list<br>When: **netmaker setup entitlement key  changed**<br>include_task: enrollment key list yml]:::includeTasks
  Netmaker___setup_mesh___Update_enrollment_key_list_enrollment_key_list_yml_6-->|Task| Netmaker___setup_mesh___Store_default_enrollment_token7[netmaker   setup mesh   store default enrollment<br>token]:::task
  Netmaker___setup_mesh___Store_default_enrollment_token7-->|Task| Netmaker___setup_mesh___Print_default_enrollment_token8[netmaker   setup mesh   print default enrollment<br>token]:::task
  Netmaker___setup_mesh___Print_default_enrollment_token8-->End
```


### Graph for facts.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___facts___Generate_API_password_when_not_set0[netmaker   facts   generate api password when not<br>set<br>When: **netmaker api password is not defined or netmaker<br>api password   length   1**]:::task
  Netmaker___facts___Generate_API_password_when_not_set0-->|Task| Netmaker___facts___Generate_MQ_password_when_not_set1[netmaker   facts   generate mq password when not<br>set<br>When: **netmaker mq password is not defined or netmaker mq<br>password   length   1**]:::task
  Netmaker___facts___Generate_MQ_password_when_not_set1-->|Task| Netmaker___facts___Generate_grafana_password_when_not_set2[netmaker   facts   generate grafana password when<br>not set<br>When: **netmaker grafana admin password is not defined or<br>netmaker grafana admin password   length   1**]:::task
  Netmaker___facts___Generate_grafana_password_when_not_set2-->|Task| Netmaker___facts___Debug_API_password3[netmaker   facts   debug api password]:::task
  Netmaker___facts___Debug_API_password3-->|Task| Netmaker___facts___Debug_MQ_password4[netmaker   facts   debug mq password]:::task
  Netmaker___facts___Debug_MQ_password4-->|Task| Netmaker___facts___Debug_default_ip_address5[netmaker   facts   debug default ip address]:::task
  Netmaker___facts___Debug_default_ip_address5-->|Task| Netmaker___facts___Debug_all_ip_addresses6[netmaker   facts   debug all ip addresses]:::task
  Netmaker___facts___Debug_all_ip_addresses6-->|Task| Netmaker___facts___Debug_default_ipv6_address7[netmaker   facts   debug default ipv6 address]:::task
  Netmaker___facts___Debug_default_ipv6_address7-->|Task| Netmaker___facts___Get_IPV4_address8[netmaker   facts   get ipv4 address]:::task
  Netmaker___facts___Get_IPV4_address8-->|Task| Netmaker___facts___Extract_IPV4_address9[netmaker   facts   extract ipv4 address]:::task
  Netmaker___facts___Extract_IPV4_address9-->|Task| Netmaker___facts___Debug_public_IPV4_address10[netmaker   facts   debug public ipv4 address<br>When: **netmaker facts public ipv4 is defined**]:::task
  Netmaker___facts___Debug_public_IPV4_address10-->|Block Start| Netmaker___facts___Find_public_IPV6_address11_block_start_0[[netmaker   facts   find public ipv6 address<br>When: **ansible default ipv6 is defined**]]:::block
  Netmaker___facts___Find_public_IPV6_address11_block_start_0-->|Task| Netmaker___facts___Get_IPV6_address0[netmaker   facts   get ipv6 address]:::task
  Netmaker___facts___Get_IPV6_address0-->|Task| Netmaker___facts___Extract_IPV4_address1[netmaker   facts   extract ipv4 address]:::task
  Netmaker___facts___Extract_IPV4_address1-->|Task| Netmaker___facts___Debug_public_IPV6_address2[netmaker   facts   debug public ipv6 address]:::task
  Netmaker___facts___Debug_public_IPV6_address2-.->|End of Block| Netmaker___facts___Find_public_IPV6_address11_block_start_0
  Netmaker___facts___Debug_public_IPV6_address2-->End
```


### Graph for enrollment_key_list.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___setup_mesh___List_enrollment_keys0[netmaker   setup mesh   list enrollment keys]:::task
  Netmaker___setup_mesh___List_enrollment_keys0-->|Task| Netmaker___setup_mesh___Store_entitlement_key_data_as_variable1[netmaker   setup mesh   store entitlement key data<br>as variable]:::task
  Netmaker___setup_mesh___Store_entitlement_key_data_as_variable1-->|Task| Netmaker___setup_mesh___Debug_enrollment_keys2[netmaker   setup mesh   debug enrollment keys]:::task
  Netmaker___setup_mesh___Debug_enrollment_keys2-->End
```


### Graph for apt.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___Apt___Install_extra_packages__apt_0[netmaker   apt   install extra packages  apt <br>When: **netmaker extra packages is defined and netmaker<br>extra packages   length   0**]:::task
  Netmaker___Apt___Install_extra_packages__apt_0-->|Task| Netmaker___Apt___Install_ansible_extra_packages__apt_1[netmaker   apt   install ansible extra packages <br>apt <br>When: **netmaker os release in netmaker ansible extra<br>packages**]:::task
  Netmaker___Apt___Install_ansible_extra_packages__apt_1-->|Task| Netmaker___Apt___Install_base_packages2[netmaker   apt   install base packages]:::task
  Netmaker___Apt___Install_base_packages2-->|Task| Netmaker___Apt___Ensure_keyring_directory_exists3[netmaker   apt   ensure keyring directory exists]:::task
  Netmaker___Apt___Ensure_keyring_directory_exists3-->|Task| Netmaker___Apt___Add_Docker_keyring4[netmaker   apt   add docker keyring]:::task
  Netmaker___Apt___Add_Docker_keyring4-->|Task| Netmaker___Apt___Add_Docker_repository5[netmaker   apt   add docker repository]:::task
  Netmaker___Apt___Add_Docker_repository5-->|Task| Netmaker___Apt___Install_netmaker_dependencies__apt_6[netmaker   apt   install netmaker dependencies <br>apt ]:::task
  Netmaker___Apt___Install_netmaker_dependencies__apt_6-->End
```


### Graph for setup_nmctl.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___setup_nmctl___Download_Netmaker_client0[netmaker   setup nmctl   download netmaker client]:::task
  Netmaker___setup_nmctl___Download_Netmaker_client0-->|Task| Netmaker___setup_nmctl___Create____netmaker_directory1[netmaker   setup nmctl   create    netmaker<br>directory]:::task
  Netmaker___setup_nmctl___Create____netmaker_directory1-->|Task| Netmaker___setup_nmctl___Configure_Netmaker_cli_config_file2[netmaker   setup nmctl   configure netmaker cli<br>config file]:::task
  Netmaker___setup_nmctl___Configure_Netmaker_cli_config_file2-->|Task| Netmaker___setup_nmctl___Test_authorization3[netmaker   setup nmctl   test authorization]:::task
  Netmaker___setup_nmctl___Test_authorization3-->|Task| Netmaker___setup_nmctl___Test_authorization_debug4[netmaker   setup nmctl   test authorization debug]:::task
  Netmaker___setup_nmctl___Test_authorization_debug4-->|Task| Netmaker___setup_mesh___Create_netmaker_network_15[netmaker   setup mesh   create netmaker network 1]:::task
  Netmaker___setup_mesh___Create_netmaker_network_15-->End
```


### Graph for docker.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___Docker___Start_and_enable_docker0[netmaker   docker   start and enable docker<br>When: **netmaker os family     redhat**]:::task
  Netmaker___Docker___Start_and_enable_docker0-->|Task| Netmaker___docker___Docker_compose_up1[netmaker   docker   docker compose up]:::task
  Netmaker___docker___Docker_compose_up1-->|Task| Netmaker___docker___Debug_docker_compose_up2[netmaker   docker   debug docker compose up]:::task
  Netmaker___docker___Debug_docker_compose_up2-->|Task| Netmaker___docker___Wait_for_certificates_to_be_valid3[netmaker   docker   wait for certificates to be<br>valid]:::task
  Netmaker___docker___Wait_for_certificates_to_be_valid3-->|Task| Netmaker___docker___debug_wait_test4[netmaker   docker   debug wait test]:::task
  Netmaker___docker___debug_wait_test4-->End
```


### Graph for yq.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___yq___Check_if_yq_in_path0[netmaker   yq   check if yq in path]:::task
  Netmaker___yq___Check_if_yq_in_path0-->|Task| Netmaker___yq___Download_yq_release1[netmaker   yq   download yq release<br>When: **netmaker yq check  rc      0**]:::task
  Netmaker___yq___Download_yq_release1-->End
```


### Graph for system_deps.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Block Start| Netmaker___system_deps___pkgng0_block_start_0[[netmaker   system deps   pkgng<br>When: **netmaker os dist in netmaker package manager <br>pkgng**]]:::block
  Netmaker___system_deps___pkgng0_block_start_0-->|Task| Netmaker___system_deps___Install_extra_packages__pkgng_0[netmaker   system deps   install extra packages <br>pkgng <br>When: **netmaker extra packages is defined and netmaker<br>extra packages   length   0**]:::task
  Netmaker___system_deps___Install_extra_packages__pkgng_0-->|Task| Netmaker___system_deps___Install_system_dependencies__pkgng_1[netmaker   system deps   install system<br>dependencies  pkgng ]:::task
  Netmaker___system_deps___Install_system_dependencies__pkgng_1-.->|End of Block| Netmaker___system_deps___pkgng0_block_start_0
  Netmaker___system_deps___Install_system_dependencies__pkgng_1-->|Block Start| Netmaker___system_deps___pacman1_block_start_0[[netmaker   system deps   pacman<br>When: **netmaker os dist in netmaker package manager <br>pacman**]]:::block
  Netmaker___system_deps___pacman1_block_start_0-->|Task| Netmaker___system_deps___Install_system_dependencies__pacman_0[netmaker   system deps   install system<br>dependencies  pacman <br>When: **netmaker extra packages is defined and netmaker<br>extra packages   length   0**]:::task
  Netmaker___system_deps___Install_system_dependencies__pacman_0-->|Task| Netmaker___system_deps___Install_system_dependencies__pacman_1[netmaker   system deps   install system<br>dependencies  pacman ]:::task
  Netmaker___system_deps___Install_system_dependencies__pacman_1-.->|End of Block| Netmaker___system_deps___pacman1_block_start_0
  Netmaker___system_deps___Install_system_dependencies__pacman_1-->|Block Start| Netmaker___system_deps___apk2_block_start_0[[netmaker   system deps   apk<br>When: **netmaker os dist in netmaker package manager <br>apk**]]:::block
  Netmaker___system_deps___apk2_block_start_0-->|Task| Netmaker___system_deps___Install_system_dependencies__apk_0[netmaker   system deps   install system<br>dependencies  apk <br>When: **netmaker extra packages is defined and netmaker<br>extra packages   length   0**]:::task
  Netmaker___system_deps___Install_system_dependencies__apk_0-->|Task| Netmaker___system_deps___Install_system_dependencies__apk_1[netmaker   system deps   install system<br>dependencies  apk ]:::task
  Netmaker___system_deps___Install_system_dependencies__apk_1-.->|End of Block| Netmaker___system_deps___apk2_block_start_0
  Netmaker___system_deps___Install_system_dependencies__apk_1-->End
```


### Graph for main.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___Main___Debug_ansible_facts0[netmaker   main   debug ansible facts]:::task
  Netmaker___Main___Debug_ansible_facts0-->|Block Start| Netmaker___Main___Verify_host_requirements1_block_start_0[[netmaker   main   verify host requirements<br>When: **netmaker verify host requirements**]]:::block
  Netmaker___Main___Verify_host_requirements1_block_start_0-->|Task| Netmaker___Main___Verify_that_host_is_running_supported_operating_system0[netmaker   main   verify that host is running<br>supported operating system]:::task
  Netmaker___Main___Verify_that_host_is_running_supported_operating_system0-->|Task| Netmaker___Main___Verify_that_host_is_running_support_architecture1[netmaker   main   verify that host is running<br>support architecture]:::task
  Netmaker___Main___Verify_that_host_is_running_support_architecture1-.->|End of Block| Netmaker___Main___Verify_host_requirements1_block_start_0
  Netmaker___Main___Verify_that_host_is_running_support_architecture1-->|Task| Netmaker___Main___Set_architecture_specific_variables2[netmaker   main   set architecture specific<br>variables]:::task
  Netmaker___Main___Set_architecture_specific_variables2-->|Task| Netmaker___Main___Debug_system_variables3[netmaker   main   debug system variables]:::task
  Netmaker___Main___Debug_system_variables3-->|Block Start| Netmaker___Main___Install_system_packages4_block_start_0[[netmaker   main   install system packages<br>When: **netmaker install system packages**]]:::block
  Netmaker___Main___Install_system_packages4_block_start_0-->|Task| Netmaker___Main___Set_architecture_specific_packages0[netmaker   main   set architecture specific<br>packages]:::task
  Netmaker___Main___Set_architecture_specific_packages0-->|Include task| Netmaker___Main___Install_system_packages_for_Red_Hat_based_systems_dnf_yml_1[netmaker   main   install system packages for red<br>hat based systems<br>When: **netmaker os family     redhat**<br>include_task: dnf yml]:::includeTasks
  Netmaker___Main___Install_system_packages_for_Red_Hat_based_systems_dnf_yml_1-->|Include task| Netmaker___Main___Install_system_packages_for_Debian_based_systems_apt_yml_2[netmaker   main   install system packages for<br>debian based systems<br>When: **netmaker os family     debian**<br>include_task: apt yml]:::includeTasks
  Netmaker___Main___Install_system_packages_for_Debian_based_systems_apt_yml_2-->|Include task| Netmaker___Main___Install_system_packages_for_other_systems_system_deps_yml_3[netmaker   main   install system packages for<br>other systems<br>When: **netmaker os family     debian  and   netmaker os<br>family     redhat**<br>include_task: system deps yml]:::includeTasks
  Netmaker___Main___Install_system_packages_for_other_systems_system_deps_yml_3-.->|End of Block| Netmaker___Main___Install_system_packages4_block_start_0
  Netmaker___Main___Install_system_packages_for_other_systems_system_deps_yml_3-->|Include task| Netmaker___Main___Install_yq_binary_yq_yml_5[netmaker   main   install yq binary<br>When: **netmaker install yq binary**<br>include_task: yq yml]:::includeTasks
  Netmaker___Main___Install_yq_binary_yq_yml_5-->|Include task| Netmaker___Main___Set_facts_for_install_facts_yml_6[netmaker   main   set facts for install<br>include_task: facts yml]:::includeTasks
  Netmaker___Main___Set_facts_for_install_facts_yml_6-->|Include task| Netmaker___Main___Install_netmaker_configurations_dl_netmaker_configs_yml_7[netmaker   main   install netmaker configurations<br>include_task: dl netmaker configs yml]:::includeTasks
  Netmaker___Main___Install_netmaker_configurations_dl_netmaker_configs_yml_7-->|Include task| Netmaker___Main___Update_env_variable_content_load_envs_yml_8[netmaker   main   update env variable content<br>include_task: load envs yml]:::includeTasks
  Netmaker___Main___Update_env_variable_content_load_envs_yml_8-->|Include task| Netmaker___Main___Start_Netmaker_docker_compose_docker_yml_9[netmaker   main   start netmaker docker compose<br>include_task: docker yml]:::includeTasks
  Netmaker___Main___Start_Netmaker_docker_compose_docker_yml_9-->|Include task| Netmaker___Main___Install_Netmaker_Client_setup_nmctl_yml_10[netmaker   main   install netmaker client<br>When: **netmaker install netmaker**<br>include_task: setup nmctl yml]:::includeTasks
  Netmaker___Main___Install_Netmaker_Client_setup_nmctl_yml_10-->|Include task| Netmaker___Main___Setup_mesh_setup_mesh_yml_11[netmaker   main   setup mesh<br>When: **netmaker install netmaker**<br>include_task: setup mesh yml]:::includeTasks
  Netmaker___Main___Setup_mesh_setup_mesh_yml_11-->|Include task| Netmaker___Main___Install_Netclient_setup_netclient_yml_12[netmaker   main   install netclient<br>When: **netmaker install netclient**<br>include_task: setup netclient yml]:::includeTasks
  Netmaker___Main___Install_Netclient_setup_netclient_yml_12-->|Include task| Netmaker___Main___Configure_Netclient_configure_netclient_yml_13[netmaker   main   configure netclient<br>When: **netmaker install netclient**<br>include_task: configure netclient yml]:::includeTasks
  Netmaker___Main___Configure_Netclient_configure_netclient_yml_13-->End
```


### Graph for dnf.yml

```mermaid
flowchart TD
Start
classDef block stroke:#3498db,stroke-width:2px;
classDef task stroke:#4b76bb,stroke-width:2px;
classDef includeTasks stroke:#16a085,stroke-width:2px;
classDef importTasks stroke:#34495e,stroke-width:2px;
classDef includeRole stroke:#2980b9,stroke-width:2px;
classDef importRole stroke:#699ba7,stroke-width:2px;
classDef includeVars stroke:#8e44ad,stroke-width:2px;
classDef rescue stroke:#665352,stroke-width:2px;

  Start-->|Task| Netmaker___Dnf___Install_extra_packages__dnf_0[netmaker   dnf   install extra packages  dnf <br>When: **netmaker extra packages is defined and netmaker<br>extra packages   length   0**]:::task
  Netmaker___Dnf___Install_extra_packages__dnf_0-->|Task| Netmaker___Dnf___Install_extra_ansible_packages__dnf_1[netmaker   dnf   install extra ansible packages <br>dnf <br>When: **netmaker os dist in netmaker ansible extra<br>packages**]:::task
  Netmaker___Dnf___Install_extra_ansible_packages__dnf_1-->|Task| Netmaker___Dnf___Install_docker_repository__dnf_2[netmaker   dnf   install docker repository  dnf ]:::task
  Netmaker___Dnf___Install_docker_repository__dnf_2-->|Task| Netmaker___Dnf___Fix_releasever_variable_in_repo_for_Amazonlinux3[netmaker   dnf   fix releasever variable in repo<br>for amazonlinux<br>When: **netmaker os dist     amazon**]:::task
  Netmaker___Dnf___Fix_releasever_variable_in_repo_for_Amazonlinux3-->|Task| Netmaker___Dnf___Install_system_dependencies__dnf_4[netmaker   dnf   install system dependencies  dnf <br>When: **netmaker os dist in netmaker package manager <br>dnf**]:::task
  Netmaker___Dnf___Install_system_dependencies__dnf_4-->End
```







#### Dependencies

No dependencies specified.
<!-- DOCSIBLE END -->
