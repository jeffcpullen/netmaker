<!-- DOCSIBLE START -->

# 📃 Role overview

## netclient

```
Role belongs to jeffpullen/netmaker
Namespace - jeffpullen
Collection - netmaker
Version - 1.0.0
Repository - http://example.com/repository
```

Description: Configure a host to install and join netclient


| Field                | Value           |
|--------------------- |-----------------|
| Readme update        | 29/07/2025 |




<details>
<summary><b>🧩 Argument Specifications in meta/argument_specs</b></summary>

#### Key: main
**Description**: Install and configure Netclient on a host


  - **netclient_token**
    - **Required**: True
    - **Type**: str
    - **Default**: none
    - **Description**: Token required to register the system.
  
  
  

  - **netclient_install_method**
    - **Required**: False
    - **Type**: str
    - **Default**: package
    - **Description**: The method that Netclient will be installed. Netmaker ships packages and docker containers as an available option.
  
      - **Choices**:
    
          - package
    
          - container
    
  
  
  

  - **netclient_package_state**
    - **Required**: False
    - **Type**: str
    - **Default**: present
    - **Description**: Setting to latest will update netclient if a newer version is available.
  
      - **Choices**:
    
          - present
    
          - latest
    
          - absent
    
  
  
  

  - **netclient_debian_keyrings_dir**
    - **Required**: False
    - **Type**: str
    - **Default**: /usr/share/keyrings
    - **Description**: The directory that Debian based systems should install the netmaker repository gpg key.
  
  
  

  - **netclient_key_install_force**
    - **Required**: False
    - **Type**: bool
    - **Default**: false
    - **Description**: Force reinstallation of gpg keys even if they already exist
  
  
  



</details>




### Defaults

**These are static variables with lower priority**

#### File: defaults/main.yml

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [netclient_token](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L2)   | NoneType | `None` |    
| [netclient_install_method](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L3)   | str | `package` |    
| [netclient_package_state](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L6)   | str | `present` |    
| [netclient_debian_keyrings_dir](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L7)   | str | `/usr/share/keyrings` |    
| [netclient_key_install_force](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L8)   | bool | `False` |    
| [netclient_docker_directory](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L12)   | str | `/root/netclient` |    
| [netclient_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L13)   | str | `root` |    
| [netclient_group](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L14)   | str | `root` |    
| [netclient_endpoint_ip](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L16)   | str | `{{ ansible_default_ipv4.address ¦ default(ansible_all_ipv4_addresses[0]) }}` |    
| [netclient_host_name](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L18)   | str | `{{ ansible_hostname }}` |    
| [netclient_static_host](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L19)   | bool | `False` |    


### Vars

**These are variables with higher priority**
#### File: vars/main.yml

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [netclient_package_supported_families](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/vars/main.yml#L3)   | list | `[]` |    
| [netclient_package_supported_families.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/vars/main.yml#L4)   | str | `Debian` |    
| [netclient_package_supported_families.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/vars/main.yml#L5)   | str | `RedHat` |    


### Tasks


#### File: tasks/Debian.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netclient ¦ Debian ¦ Ensure keyring directory exists | ansible.builtin.file | False |
| Netclient ¦ Debian ¦ Check if gpg key is installed | ansible.builtin.stat | False |
| Netclient ¦ Debian ¦ Install Netclient keyring | block | True |
| Netclient ¦ Debian ¦ Install required gnupg and apt-utils package | ansible.builtin.apt | False |
| Netclient ¦ Debian ¦ Download Netclient keyring | ansible.builtin.get_url | False |
| Netclient ¦ Debian ¦ Dearmor GPG key | ansible.builtin.command | False |
| Netclient ¦ Debian ¦ Add Netclient APT repository | ansible.builtin.apt_repository | False |
| Netclient ¦ Debian ¦ Install Netclient package | ansible.builtin.apt | False |

#### File: tasks/docker.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netclient ¦ Docker ¦ Ensure docker context directory exists | ansible.builtin.file | False |
| Netclient ¦ Docker ¦ Deploy docker-compose.yml | ansible.builtin.template | False |
| Netclient ¦ docker ¦ Docker compose up | community.docker.docker_compose_v2 | True |

#### File: tasks/main.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netclient ¦ Main ¦ Netclient package installation | block | True |
| Netclient ¦ Main ¦ Set architecture specific variables | ansible.builtin.set_fact | False |
| Netclient ¦ Main ¦ Debug system variables | ansible.builtin.debug | False |
| Netclient ¦ Main ¦ Check OS family is supported for package install method | ansible.builtin.assert | False |
| Netclient ¦ Main ¦ Call os family specific package installation method | ansible.builtin.include_tasks | False |
| Netclient ¦ Main ¦ Netclient Docker installation | ansible.builtin.include_tasks | True |

#### File: tasks/RedHat.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Netclient ¦ RedHat ¦ Add Netclient repository | ansible.builtin.yum_repository | False |
| Netclient ¦ RedHat ¦ Install Netclient package | ansible.builtin.dnf | False |


## Task Flow Graphs



### Graph for RedHat.yml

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

  Start-->|Task| Netclient___RedHat___Add_Netclient_repository0[netclient   redhat   add netclient repository]:::task
  Netclient___RedHat___Add_Netclient_repository0-->|Task| Netclient___RedHat___Install_Netclient_package1[netclient   redhat   install netclient package]:::task
  Netclient___RedHat___Install_Netclient_package1-->End
```


### Graph for Debian.yml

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

  Start-->|Task| Netclient___Debian___Ensure_keyring_directory_exists0[netclient   debian   ensure keyring directory<br>exists]:::task
  Netclient___Debian___Ensure_keyring_directory_exists0-->|Task| Netclient___Debian___Check_if_gpg_key_is_installed1[netclient   debian   check if gpg key is installed]:::task
  Netclient___Debian___Check_if_gpg_key_is_installed1-->|Block Start| Netclient___Debian___Install_Netclient_keyring2_block_start_0[[netclient   debian   install netclient keyring<br>When: **not   netclient apt key stat stat exists or<br>netclient key install force**]]:::block
  Netclient___Debian___Install_Netclient_keyring2_block_start_0-->|Task| Netclient___Debian___Install_required_gnupg_and_apt_utils_package0[netclient   debian   install required gnupg and<br>apt utils package]:::task
  Netclient___Debian___Install_required_gnupg_and_apt_utils_package0-->|Task| Netclient___Debian___Download_Netclient_keyring1[netclient   debian   download netclient keyring]:::task
  Netclient___Debian___Download_Netclient_keyring1-->|Task| Netclient___Debian___Dearmor_GPG_key2[netclient   debian   dearmor gpg key]:::task
  Netclient___Debian___Dearmor_GPG_key2-.->|End of Block| Netclient___Debian___Install_Netclient_keyring2_block_start_0
  Netclient___Debian___Dearmor_GPG_key2-->|Task| Netclient___Debian___Add_Netclient_APT_repository3[netclient   debian   add netclient apt repository]:::task
  Netclient___Debian___Add_Netclient_APT_repository3-->|Task| Netclient___Debian___Install_Netclient_package4[netclient   debian   install netclient package]:::task
  Netclient___Debian___Install_Netclient_package4-->End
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

  Start-->|Task| Netclient___Docker___Ensure_docker_context_directory_exists0[netclient   docker   ensure docker context<br>directory exists]:::task
  Netclient___Docker___Ensure_docker_context_directory_exists0-->|Task| Netclient___Docker___Deploy_docker_compose_yml1[netclient   docker   deploy docker compose yml]:::task
  Netclient___Docker___Deploy_docker_compose_yml1-->|Task| Netclient___docker___Docker_compose_up2[netclient   docker   docker compose up<br>When: **inventory hostname not in groups  molecule**]:::task
  Netclient___docker___Docker_compose_up2-->End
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

  Start-->|Block Start| Netclient___Main___Netclient_package_installation0_block_start_0[[netclient   main   netclient package installation<br>When: **netclient install method     package**]]:::block
  Netclient___Main___Netclient_package_installation0_block_start_0-->|Task| Netclient___Main___Set_architecture_specific_variables0[netclient   main   set architecture specific<br>variables]:::task
  Netclient___Main___Set_architecture_specific_variables0-->|Task| Netclient___Main___Debug_system_variables1[netclient   main   debug system variables]:::task
  Netclient___Main___Debug_system_variables1-->|Task| Netclient___Main___Check_OS_family_is_supported_for_package_install_method2[netclient   main   check os family is supported<br>for package install method]:::task
  Netclient___Main___Check_OS_family_is_supported_for_package_install_method2-->|Include task| Netclient___Main___Call_os_family_specific_package_installation_method____ansible_facts__os_family______yml_3[netclient   main   call os family specific package<br>installation method<br>include_task:    ansible facts  os family      yml]:::includeTasks
  Netclient___Main___Call_os_family_specific_package_installation_method____ansible_facts__os_family______yml_3-.->|End of Block| Netclient___Main___Netclient_package_installation0_block_start_0
  Netclient___Main___Call_os_family_specific_package_installation_method____ansible_facts__os_family______yml_3-->|Include task| Netclient___Main___Netclient_Docker_installation_docker_yml_1[netclient   main   netclient docker installation<br>When: **netclient install method     container**<br>include_task: docker yml]:::includeTasks
  Netclient___Main___Netclient_Docker_installation_docker_yml_1-->End
```


## Playbook

```yml
---

- name: Test netclient role playbook
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Test jeffpullen.netmaker.netclient
      ansible.builtin.include_role:
        name: jeffpullen.netmaker.netclient

...

```
## Playbook graph
```mermaid
flowchart TD
  hosts[localhost]-->|Include role| Test_jeffpullen_netmaker_netclient_jeffpullen_netmaker_netclient_0(test jeffpullen netmaker netclient<br>include_role: jeffpullen netmaker netclient):::includeRole
```

## Author Information
Jeff Pullen

#### License

GPL-2.0-or-later

#### Minimum Ansible Version

2.14

#### Platforms

No platforms specified.

#### Dependencies

No dependencies specified.
<!-- DOCSIBLE END -->
