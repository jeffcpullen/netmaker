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
| [netmaker_server_broker_endpoint](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L104)   | str | `ws://mq:1883` |    
| [netmaker_verbosity](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L105)   | int | `1` |    
| [netmaker_debug](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L106)   | str | `off` |    
| [netmaker_rest_backend](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L107)   | str | `on` |    
| [netmaker_disable_remote_ip_check](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L108)   | str | `off` |    
| [netmaker_telemetry](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L109)   | str | `on` |    
| [netmaker_auth_provider](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L110)   | NoneType | `None` |    
| [netmaker_client_id](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L111)   | NoneType | `None` |    
| [netmaker_client_secret](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L112)   | NoneType | `None` |    
| [netmaker_azure_tenant](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L113)   | NoneType | `None` |    
| [netmaker_oidc_issuer](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L114)   | NoneType | `None` |    
| [netmaker_exporter_api_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L115)   | int | `8085` |    
| [netmaker_jwt_validity_duration](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L116)   | int | `43200` |    
| [netmaker_rac_restrict_to_single_network](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L117)   | str | `false` |    
| [netmaker_caching_enabled](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L118)   | str | `true` |    
| [netmaker_endpoint_detection](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L119)   | str | `true` |    
| [netmaker_smtp_host](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L120)   | str | `smtp.gmail.com` |    
| [netmaker_smtp_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L121)   | int | `587` |    
| [netmaker_email_sender_address](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L122)   | NoneType | `None` |    
| [netmaker_email_sender_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L123)   | NoneType | `None` |    
| [netmaker_email_sender_password](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L124)   | NoneType | `None` |    
| [netmaker_database](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L127)   | str | `sqlite` |    
| [netmaker_sql_host](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L129)   | NoneType | `None` |    
| [netmaker_sql_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L130)   | int | `5432` |    
| [netmaker_sql_db](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L132)   | NoneType | `None` |    
| [netmaker_sql_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L133)   | str | `netmaker` |    
| [netmaker_sql_pass](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L135)   | NoneType | `None` |    
| [netmaker_sql_ssl_mode](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L137)   | str | `verify-full` |    
| [netmaker_repo_base](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L145)   | str | `https://raw.githubusercontent.com/gravitl/netmaker/` |    
| [netmaker_repo_branch](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L146)   | str | `master` |    
| [netmaker_repo](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L147)   | str | `{{ netmaker_repo_base }}/{{ netmaker_repo_branch }}` |    
| [netmaker_configs](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L151)   | list | `[]` |    
| [netmaker_configs.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L152)   | dict | `{}` |    
| [netmaker_configs.0.**name**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L152)   | str | `default_env` |    
| [netmaker_configs.0.**dest**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L153)   | str | `{{ netmaker_dir['path'] }}/netmaker.default.env` |    
| [netmaker_configs.0.**source**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L154)   | str | `{{ netmaker_repo }}/scripts/netmaker.default.env` |    
| [netmaker_configs.0.**pro_only**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L155)   | bool | `False` |    
| [netmaker_configs.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L156)   | dict | `{}` |    
| [netmaker_configs.1.**name**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L156)   | str | `mosquitto_conf` |    
| [netmaker_configs.1.**dest**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L157)   | str | `{{ netmaker_dir['path'] }}/mosquitto.conf` |    
| [netmaker_configs.1.**source**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L158)   | str | `{{ netmaker_repo }}/docker/mosquitto.conf` |    
| [netmaker_configs.1.**pro_only**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L159)   | bool | `False` |    
| [netmaker_configs.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L160)   | dict | `{}` |    
| [netmaker_configs.2.**name**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L160)   | str | `wait_sh` |    
| [netmaker_configs.2.**dest**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L161)   | str | `{{ netmaker_dir['path'] }}/wait.sh` |    
| [netmaker_configs.2.**source**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L162)   | str | `{{ netmaker_repo }}/docker/wait.sh` |    
| [netmaker_configs.2.**mode**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L163)   | str | `0750` |    
| [netmaker_configs.2.**pro_only**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L164)   | bool | `False` |    
| [netmaker_install_yq_binary](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L167)   | bool | `True` |    
| [netmaker_install_netmaker](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L168)   | bool | `True` |    
| [netmaker_install_netclient](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L169)   | bool | `True` |    


### Vars

**These are variables with higher priority**
#### File: vars/main.yml

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [netmaker_yq_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L4)   | str | `https://github.com/mikefarah/yq/releases/download` |    
| [netmaker_yq_dest](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L5)   | str | `/usr/bin/yq` |    
| [netmaker_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L8)   | str | `https://github.com/gravitl/netmaker/releases/download` |    
| [netmaker_nmctl_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L9)   | str | `/usr/bin/nmctl` |    
| [netmaker_nc_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L10)   | str | `https://github.com/gravitl/netclient/releases/download` |    
| [netmaker_nc_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L11)   | str | `{{ netmaker_dir['path'] }}/netclient` |    


### Tasks


#### File: tasks/configure_netclient.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ configure_netclient ¦ Read node ID | ansible.builtin.command | False |
| Netmaker ¦ configure_netclient ¦ Debug netclient node id | ansible.builtin.set_fact | False |
| Netmaker ¦ configure_netclient ¦ Read host ID | ansible.builtin.command | False |
| Netmaker ¦ configure_netclient ¦ Debug netclient host id | ansible.builtin.set_fact | False |
| Netmaker ¦ configure_netclient ¦ Check if host is default. | ansible.builtin.command | False |
| Netmaker ¦ configure_netclient ¦ Set as default host. | ansible.builtin.command | True |
| Netmaker ¦ configure_netclient ¦ Pause for 5 seconds to build app cache | ansible.builtin.pause | True |
| Netmaker ¦ configure_netclient ¦ Create remote access gateway. | ansible.builtin.command | False |
| Netmaker ¦ configure_netclient ¦ Configure failover (pro only) | ansible.builtin.uri | True |

#### File: tasks/dl_netmaker_configs.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ dl_netmaker_configs ¦ Create netmaker directory | ansible.builtin.file | False |
| Netmaker ¦ dl_netmaker_configs ¦ Download configs {{ __netmaker_dl_config['name'] ¦ default('') }} | ansible.builtin.get_url | True |
| Netmaker ¦ dl_netmaker_configs ¦ Download pro only configs {{ __netmaker_dl_config['name'] ¦ default('') }} | ansible.builtin.get_url | True |
| Netmaker ¦ dl_netmaker_configs ¦ Link .env to user config | ansible.builtin.file | False |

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
| Netmaker ¦ load_envs ¦ Save env variables when postgresql enabled | ansible.builtin.include_tasks | True |
| Netmaker ¦ load_envs ¦ Update netmaker.env file | ansible.builtin.template | False |
| Netmaker ¦ load_envs ¦ Update Caddyfile file | ansible.builtin.template | False |
| Netmaker ¦ load_envs ¦ Update docker-compose.yml file | ansible.builtin.template | False |
| Netmaker ¦ load_envs ¦ Update docker-compose.override.yml file | ansible.builtin.template | False |

#### File: tasks/main.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netmaker ¦ Main ¦ Set architecture specific variable | ansible.builtin.set_fact | False |
| Netmaker ¦ Main ¦ Install custom CA bundle | ansible.builtin.get_url | True |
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
  Netmaker___configure_netclient___Debug_netclient_host_id3-->|Task| Netmaker___configure_netclient___Check_if_host_is_default_4[netmaker   configure netclient   check if host is<br>default ]:::task
  Netmaker___configure_netclient___Check_if_host_is_default_4-->|Task| Netmaker___configure_netclient___Set_as_default_host_5[netmaker   configure netclient   set as default<br>host <br>When: **not     netmaker netclient host default check <br>stdout     default false    bool**]:::task
  Netmaker___configure_netclient___Set_as_default_host_5-->|Task| Netmaker___configure_netclient___Pause_for_5_seconds_to_build_app_cache6[netmaker   configure netclient   pause for 5<br>seconds to build app cache<br>When: **not     netmaker netclient host default check  <br>default false    bool**]:::task
  Netmaker___configure_netclient___Pause_for_5_seconds_to_build_app_cache6-->|Task| Netmaker___configure_netclient___Create_remote_access_gateway_7[netmaker   configure netclient   create remote<br>access gateway ]:::task
  Netmaker___configure_netclient___Create_remote_access_gateway_7-->|Task| Netmaker___configure_netclient___Configure_failover__pro_only_8[netmaker   configure netclient   configure<br>failover  pro only <br>When: **netmaker install type     pro**]:::task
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
  Netmaker___load_envs___Save_env_variables__professional_version_only__save_config_yml_5-->|Include task| Netmaker___load_envs___Save_env_variables_when_postgresql_enabled_save_config_yml_6[netmaker   load envs   save env variables when<br>postgresql enabled<br>When: **netmaker database     postgres**<br>include_task: save config yml]:::includeTasks
  Netmaker___load_envs___Save_env_variables_when_postgresql_enabled_save_config_yml_6-->|Task| Netmaker___load_envs___Update_netmaker_env_file7[netmaker   load envs   update netmaker env file]:::task
  Netmaker___load_envs___Update_netmaker_env_file7-->|Task| Netmaker___load_envs___Update_Caddyfile_file8[netmaker   load envs   update caddyfile file]:::task
  Netmaker___load_envs___Update_Caddyfile_file8-->|Task| Netmaker___load_envs___Update_docker_compose_yml_file9[netmaker   load envs   update docker compose yml<br>file]:::task
  Netmaker___load_envs___Update_docker_compose_yml_file9-->|Task| Netmaker___load_envs___Update_docker_compose_override_yml_file10[netmaker   load envs   update docker compose<br>override yml file]:::task
  Netmaker___load_envs___Update_docker_compose_override_yml_file10-->End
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

  Start-->|Task| Netmaker___Main___Set_architecture_specific_variable0[netmaker   main   set architecture specific<br>variable]:::task
  Netmaker___Main___Set_architecture_specific_variable0-->|Task| Netmaker___Main___Install_custom_CA_bundle1[netmaker   main   install custom ca bundle<br>When: **netmaker ca bundle url is defined and netmaker ca<br>bundle url   length   0**]:::task
  Netmaker___Main___Install_custom_CA_bundle1-->|Include task| Netmaker___Main___Install_yq_binary_yq_yml_2[netmaker   main   install yq binary<br>When: **netmaker install yq binary**<br>include_task: yq yml]:::includeTasks
  Netmaker___Main___Install_yq_binary_yq_yml_2-->|Include task| Netmaker___Main___Set_facts_for_install_facts_yml_3[netmaker   main   set facts for install<br>include_task: facts yml]:::includeTasks
  Netmaker___Main___Set_facts_for_install_facts_yml_3-->|Include task| Netmaker___Main___Install_netmaker_configurations_dl_netmaker_configs_yml_4[netmaker   main   install netmaker configurations<br>include_task: dl netmaker configs yml]:::includeTasks
  Netmaker___Main___Install_netmaker_configurations_dl_netmaker_configs_yml_4-->|Include task| Netmaker___Main___Update_env_variable_content_load_envs_yml_5[netmaker   main   update env variable content<br>include_task: load envs yml]:::includeTasks
  Netmaker___Main___Update_env_variable_content_load_envs_yml_5-->|Include task| Netmaker___Main___Start_Netmaker_docker_compose_docker_yml_6[netmaker   main   start netmaker docker compose<br>include_task: docker yml]:::includeTasks
  Netmaker___Main___Start_Netmaker_docker_compose_docker_yml_6-->|Include task| Netmaker___Main___Install_Netmaker_Client_setup_nmctl_yml_7[netmaker   main   install netmaker client<br>When: **netmaker install netmaker**<br>include_task: setup nmctl yml]:::includeTasks
  Netmaker___Main___Install_Netmaker_Client_setup_nmctl_yml_7-->|Include task| Netmaker___Main___Setup_mesh_setup_mesh_yml_8[netmaker   main   setup mesh<br>When: **netmaker install netmaker**<br>include_task: setup mesh yml]:::includeTasks
  Netmaker___Main___Setup_mesh_setup_mesh_yml_8-->|Include task| Netmaker___Main___Install_Netclient_setup_netclient_yml_9[netmaker   main   install netclient<br>When: **netmaker install netclient**<br>include_task: setup netclient yml]:::includeTasks
  Netmaker___Main___Install_Netclient_setup_netclient_yml_9-->|Include task| Netmaker___Main___Configure_Netclient_configure_netclient_yml_10[netmaker   main   configure netclient<br>When: **netmaker install netclient**<br>include_task: configure netclient yml]:::includeTasks
  Netmaker___Main___Configure_Netclient_configure_netclient_yml_10-->End
```







#### Dependencies

No dependencies specified.
<!-- DOCSIBLE END -->
