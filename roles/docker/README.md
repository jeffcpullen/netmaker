<!-- DOCSIBLE START -->

# 📃 Role overview

## docker

```
Role belongs to jeffpullen/netmaker
Namespace - jeffpullen
Collection - netmaker
Version - 1.0.0
Repository - http://example.com/repository
```

Description: Configure a host to run the Docker daemon


| Field                | Value           |
|--------------------- |-----------------|
| Readme update        | 29/07/2025 |




<details>
<summary><b>🧩 Argument Specifications in meta/argument_specs</b></summary>

#### Key: main
**Description**: Configures a system to host Docker containers


  - **docker_verify_host_requirements**
    - **Required**: False
    - **Type**: bool
    - **Default**: True
    - **Description**: This ensures that the system matches the supported OS before attempting any configuration.
  
  
  

  - **docker_install_system_packages**
    - **Required**: False
    - **Type**: bool
    - **Default**: True
    - **Description**: This enables/disables the installation of system packages needed to install Docker, configuration of the Docker repository, and installation of Docker itself. When set to false, the role only manages the service state of the Docker daemon.
  
  
  

  - **docker_extra_packages**
    - **Required**: False
    - **Type**: list
    - **Default**: []
    - **Description**: List of package names that should be installed first. This list is applied to all targetted hosts regardless of OS distribution.
  
  
  

  - **docker_package_state**
    - **Required**: False
    - **Type**: str
    - **Default**: present
    - **Description**: Global setting for package installations. Setting to latest will update present package versions.
  
      - **Choices**:
    
          - present
    
          - latest
    
  
  
  

  - **docker_start_and_enable**
    - **Required**: False
    - **Type**: bool
    - **Default**: True
    - **Description**: When set to false the docker system service is not managed.
  
  
  

  - **docker_systemd_state**
    - **Required**: False
    - **Type**: str
    - **Default**: started
    - **Description**: The state of the docker systemd service to enforce.
  
      - **Choices**:
    
          - started
    
          - stopped
    
  
  
  

  - **docker_systemd_enabled**
    - **Required**: False
    - **Type**: bool
    - **Default**: True
    - **Description**: Whether the Docker unit should start on boot.
  
  
  



</details>




### Defaults

**These are static variables with lower priority**

#### File: defaults/main.yml

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [docker_verify_host_requirements](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L3)   | bool | `True` |    
| [docker_install_system_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L4)   | bool | `True` |    
| [docker_extra_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L8)   | list | `[]` |    
| [docker_package_state](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L11)   | str | `present` |    
| [docker_start_and_enable](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L14)   | bool | `True` |    
| [docker_systemd_state](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L15)   | str | `started` |    
| [docker_systemd_enabled](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L16)   | bool | `True` |    


### Vars

**These are variables with higher priority**
#### File: vars/main.yml

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [docker_docker_os_map](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L4)   | dict | `{}` |    
| [docker_docker_os_map.**Fedora**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L5)   | str | `fedora` |    
| [docker_docker_os_map.**CentOS**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L6)   | str | `centos` |    
| [docker_docker_os_map.**RedHat**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L7)   | str | `rhel` |    
| [docker_docker_os_map.**Amazon**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L8)   | str | `centos` |    
| [docker_supported_os](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L11)   | list | `[]` |    
| [docker_supported_os.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L12)   | str | `CentOS` |    
| [docker_supported_os.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L13)   | str | `Fedora` |    
| [docker_supported_os.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L14)   | str | `RedHat` |    
| [docker_supported_os.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L15)   | str | `Amazon` |    
| [docker_supported_os.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L16)   | str | `Archlinux` |    
| [docker_supported_os.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L17)   | str | `FreeBSD` |    
| [docker_supported_os.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L18)   | str | `Alpine` |    
| [docker_supported_os.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L19)   | str | `Debian` |    
| [docker_supported_os.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L20)   | str | `Ubuntu` |    
| [docker_package_manager](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L22)   | dict | `{}` |    
| [docker_package_manager.**dnf**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L23)   | list | `[]` |    
| [docker_package_manager.dnf.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L24)   | str | `CentOS` |    
| [docker_package_manager.dnf.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L25)   | str | `Fedora` |    
| [docker_package_manager.dnf.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L26)   | str | `RedHat` |    
| [docker_package_manager.dnf.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L27)   | str | `Amazon` |    
| [docker_package_manager.**pacman**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L28)   | list | `[]` |    
| [docker_package_manager.pacman.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L29)   | str | `Archlinux` |    
| [docker_package_manager.**pkgng**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L30)   | list | `[]` |    
| [docker_package_manager.pkgng.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L31)   | str | `FreeBSD` |    
| [docker_package_manager.**apk**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L32)   | list | `[]` |    
| [docker_package_manager.apk.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L33)   | str | `Alpine` |    
| [docker_package_manager.**apt**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L34)   | list | `[]` |    
| [docker_package_manager.apt.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L35)   | str | `Debian` |    
| [docker_package_manager.apt.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L36)   | str | `Ubuntu` |    
| [docker_package_deps](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L39)   | dict | `{}` |    
| [docker_package_deps.**CentOS**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L40)   | list | `[]` |    
| [docker_package_deps.CentOS.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L41)   | str | `wget` |    
| [docker_package_deps.CentOS.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L42)   | str | `git` |    
| [docker_package_deps.CentOS.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L43)   | str | `wireguard-tools` |    
| [docker_package_deps.CentOS.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L44)   | str | `jq` |    
| [docker_package_deps.CentOS.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L45)   | str | `bind-utils` |    
| [docker_package_deps.CentOS.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L46)   | str | `docker-ce` |    
| [docker_package_deps.CentOS.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L47)   | str | `docker-ce-cli` |    
| [docker_package_deps.CentOS.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L48)   | str | `containerd.io` |    
| [docker_package_deps.CentOS.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L49)   | str | `docker-buildx-plugin` |    
| [docker_package_deps.CentOS.**9**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L50)   | str | `docker-compose-plugin` |    
| [docker_package_deps.CentOS.**10**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L51)   | str | `grep` |    
| [docker_package_deps.CentOS.**11**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L52)   | str | `gawk` |    
| [docker_package_deps.**Amazon**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L53)   | list | `[]` |    
| [docker_package_deps.Amazon.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L54)   | str | `git` |    
| [docker_package_deps.Amazon.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L55)   | str | `wireguard-tools` |    
| [docker_package_deps.Amazon.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L56)   | str | `bind-utils` |    
| [docker_package_deps.Amazon.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L57)   | str | `jq` |    
| [docker_package_deps.Amazon.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L58)   | str | `docker` |    
| [docker_package_deps.Amazon.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L59)   | str | `grep` |    
| [docker_package_deps.Amazon.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L60)   | str | `gawk` |    
| [docker_package_deps.**Fedora**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L61)   | list | `[]` |    
| [docker_package_deps.Fedora.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L62)   | str | `wget` |    
| [docker_package_deps.Fedora.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L63)   | str | `git` |    
| [docker_package_deps.Fedora.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L64)   | str | `wireguard-tools` |    
| [docker_package_deps.Fedora.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L65)   | str | `bind-utils` |    
| [docker_package_deps.Fedora.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L66)   | str | `jq` |    
| [docker_package_deps.Fedora.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L67)   | str | `docker-ce` |    
| [docker_package_deps.Fedora.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L68)   | str | `docker-ce-cli` |    
| [docker_package_deps.Fedora.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L69)   | str | `containerd.io` |    
| [docker_package_deps.Fedora.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L70)   | str | `docker-buildx-plugin` |    
| [docker_package_deps.Fedora.**9**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L71)   | str | `docker-compose-plugin` |    
| [docker_package_deps.Fedora.**10**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L72)   | str | `grep` |    
| [docker_package_deps.Fedora.**11**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L73)   | str | `gawk` |    
| [docker_package_deps.**RedHat**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L74)   | list | `[]` |    
| [docker_package_deps.RedHat.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L75)   | str | `wget` |    
| [docker_package_deps.RedHat.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L76)   | str | `git` |    
| [docker_package_deps.RedHat.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L77)   | str | `wireguard-tools` |    
| [docker_package_deps.RedHat.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L78)   | str | `jq` |    
| [docker_package_deps.RedHat.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L79)   | str | `bind-utils` |    
| [docker_package_deps.RedHat.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L80)   | str | `docker-ce` |    
| [docker_package_deps.RedHat.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L81)   | str | `docker-ce-cli` |    
| [docker_package_deps.RedHat.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L82)   | str | `containerd.io` |    
| [docker_package_deps.RedHat.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L83)   | str | `docker-buildx-plugin` |    
| [docker_package_deps.RedHat.**9**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L84)   | str | `docker-compose-plugin` |    
| [docker_package_deps.RedHat.**10**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L85)   | str | `grep` |    
| [docker_package_deps.RedHat.**11**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L86)   | str | `gawk` |    
| [docker_package_deps.**Archlinux**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L87)   | list | `[]` |    
| [docker_package_deps.Archlinux.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L88)   | str | `git` |    
| [docker_package_deps.Archlinux.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L89)   | str | `wireguard-tools` |    
| [docker_package_deps.Archlinux.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L90)   | str | `dnsutils` |    
| [docker_package_deps.Archlinux.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L91)   | str | `jq` |    
| [docker_package_deps.Archlinux.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L92)   | str | `docker.io` |    
| [docker_package_deps.Archlinux.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L93)   | str | `docker-compose` |    
| [docker_package_deps.Archlinux.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L94)   | str | `grep` |    
| [docker_package_deps.Archlinux.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L95)   | str | `gawk` |    
| [docker_package_deps.**FreeBSD**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L96)   | list | `[]` |    
| [docker_package_deps.FreeBSD.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L97)   | str | `git` |    
| [docker_package_deps.FreeBSD.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L98)   | str | `wireguard` |    
| [docker_package_deps.FreeBSD.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L99)   | str | `wget` |    
| [docker_package_deps.FreeBSD.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L100)   | str | `jq` |    
| [docker_package_deps.FreeBSD.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L101)   | str | `docker.io` |    
| [docker_package_deps.FreeBSD.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L102)   | str | `docker-compose` |    
| [docker_package_deps.FreeBSD.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L103)   | str | `grep` |    
| [docker_package_deps.FreeBSD.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L104)   | str | `gawk` |    
| [docker_package_deps.**Alpine**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L105)   | str | `<multiline value: folded_strip>` |    
| [docker_package_deps.**Debian**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L113)   | list | `[]` |    
| [docker_package_deps.Debian.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L114)   | str | `git` |    
| [docker_package_deps.Debian.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L115)   | str | `wireguard-tools` |    
| [docker_package_deps.Debian.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L116)   | str | `dnsutils` |    
| [docker_package_deps.Debian.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L117)   | str | `jq` |    
| [docker_package_deps.Debian.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L118)   | str | `docker-ce` |    
| [docker_package_deps.Debian.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L119)   | str | `docker-ce-cli` |    
| [docker_package_deps.Debian.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L120)   | str | `containerd.io` |    
| [docker_package_deps.Debian.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L121)   | str | `docker-buildx-plugin` |    
| [docker_package_deps.Debian.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L122)   | str | `docker-compose-plugin` |    
| [docker_package_deps.Debian.**9**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L123)   | str | `grep` |    
| [docker_package_deps.Debian.**10**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L124)   | str | `gawk` |    
| [docker_package_deps.**Ubuntu**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L125)   | list | `[]` |    
| [docker_package_deps.Ubuntu.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L126)   | str | `git` |    
| [docker_package_deps.Ubuntu.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L127)   | str | `wireguard-tools` |    
| [docker_package_deps.Ubuntu.**2**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L128)   | str | `dnsutils` |    
| [docker_package_deps.Ubuntu.**3**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L129)   | str | `jq` |    
| [docker_package_deps.Ubuntu.**4**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L130)   | str | `docker-ce` |    
| [docker_package_deps.Ubuntu.**5**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L131)   | str | `docker-ce-cli` |    
| [docker_package_deps.Ubuntu.**6**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L132)   | str | `containerd.io` |    
| [docker_package_deps.Ubuntu.**7**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L133)   | str | `docker-buildx-plugin` |    
| [docker_package_deps.Ubuntu.**8**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L134)   | str | `docker-compose-plugin` |    
| [docker_package_deps.Ubuntu.**9**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L135)   | str | `grep` |    
| [docker_package_deps.Ubuntu.**10**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L136)   | str | `gawk` |    
| [docker_ansible_extra_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L140)   | dict | `{}` |    
| [docker_ansible_extra_packages.**noble**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L141)   | list | `[]` |    
| [docker_ansible_extra_packages.noble.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L142)   | str | `python3-packaging` |    
| [docker_ansible_extra_packages.noble.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L143)   | str | `which` |    
| [docker_ansible_extra_packages.**bookworm**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L144)   | list | `[]` |    
| [docker_ansible_extra_packages.bookworm.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L145)   | str | `python3-packaging` |    
| [docker_ansible_extra_packages.bookworm.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L146)   | str | `which` |    
| [docker_ansible_extra_packages.**bullseye**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L147)   | list | `[]` |    
| [docker_ansible_extra_packages.bullseye.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L148)   | str | `python3-packaging` |    
| [docker_ansible_extra_packages.bullseye.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L150)   | str | `debianutils` |    
| [docker_ansible_extra_packages.**CentOS**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L151)   | list | `[]` |    
| [docker_ansible_extra_packages.CentOS.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L152)   | str | `dnf-plugins-core` |    
| [docker_ansible_extra_packages.CentOS.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L153)   | str | `which` |    
| [docker_ansible_extra_packages.**Fedora**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L154)   | list | `[]` |    
| [docker_ansible_extra_packages.Fedora.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L155)   | str | `dnf-plugins-core` |    
| [docker_ansible_extra_packages.Fedora.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L156)   | str | `which` |    
| [docker_ansible_extra_packages.**RedHat**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L157)   | list | `[]` |    
| [docker_ansible_extra_packages.RedHat.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L158)   | str | `dnf-plugins-core` |    
| [docker_ansible_extra_packages.RedHat.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L159)   | str | `which` |    
| [docker_ansible_extra_packages.**Amazon**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L160)   | list | `[]` |    
| [docker_ansible_extra_packages.Amazon.**0**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L161)   | str | `dnf-plugins-core` |    
| [docker_ansible_extra_packages.Amazon.**1**](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L162)   | str | `which` |    


### Tasks


#### File: tasks/apt.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Docker ¦ Apt ¦ Install extra packages (apt) | ansible.builtin.apt | True |
| Docker ¦ Apt ¦ Install ansible extra packages (apt) | ansible.builtin.apt | True |
| Docker ¦ Apt ¦ Install base packages | ansible.builtin.apt | False |
| Docker ¦ Apt ¦ Ensure keyring directory exists | ansible.builtin.file | False |
| Docker ¦ Apt ¦ Add Docker keyring | ansible.builtin.get_url | False |
| Docker ¦ Apt ¦ Add Docker repository | ansible.builtin.apt_repository | False |
| Docker ¦ Apt ¦ Install docker dependencies (apt) | ansible.builtin.apt | False |

#### File: tasks/dnf.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Docker ¦ Dnf ¦ Install extra packages (dnf) | ansible.builtin.dnf | True |
| Docker ¦ Dnf ¦ Install extra ansible packages (dnf) | ansible.builtin.dnf | True |
| Docker ¦ Dnf ¦ Install docker repository (dnf) | ansible.builtin.yum_repository | False |
| Docker ¦ Dnf ¦ Fix releasever variable in repo for Amazonlinux | ansible.builtin.replace | True |
| Docker ¦ Dnf ¦ Install system dependencies (dnf) | ansible.builtin.dnf | True |

#### File: tasks/docker.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Docker ¦ Docker ¦ Start and enable docker | ansible.builtin.systemd | True |

#### File: tasks/main.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Docker ¦ Main ¦ Verify host requirements | block | True |
| Docker ¦ Main ¦ Verify that host is running supported operating system | ansible.builtin.assert | False |
| Docker ¦ Main ¦ Verify that host is running support architecture | ansible.builtin.assert | False |
| Docker ¦ Main ¦ Set architecture specific variables | ansible.builtin.set_fact | False |
| Docker ¦ Main ¦ Debug system variables | ansible.builtin.debug | False |
| Docker ¦ Main ¦ Install system packages | block | True |
| Docker ¦ Main ¦ Set architecture specific packages | ansible.builtin.set_fact | False |
| Docker ¦ Main ¦ Install system packages for Red Hat based systems | ansible.builtin.include_tasks | True |
| Docker ¦ Main ¦ Install system packages for Debian based systems | ansible.builtin.include_tasks | True |
| Docker ¦ Main ¦ Install system packages for other systems | ansible.builtin.include_tasks | True |
| Docker ¦ Main ¦ Start and enable Docker service | ansible.builtin.include_tasks | True |

#### File: tasks/system_deps.yml

| Name | Module | Has Conditions |
| ---- | ------ | -------------- |
| Docker ¦ system_deps ¦ pkgng | block | True |
| Docker ¦ system_deps ¦ Install extra packages (pkgng) | community.general.pkgng | True |
| Docker ¦ system_deps ¦ Install system dependencies (pkgng) | community.general.pkgng | False |
| Docker ¦ system_deps ¦ pacman | block | True |
| Docker ¦ system_deps ¦ Install system dependencies (pacman) | community.general.pacman | True |
| Docker ¦ system_deps ¦ Install system dependencies (pacman) | community.general.pacman | False |
| Docker ¦ system_deps ¦ apk | block | True |
| Docker ¦ system_deps ¦ Install system dependencies (apk) | community.general.apk | True |
| Docker ¦ system_deps ¦ Install system dependencies (apk) | community.general.apk | False |


## Task Flow Graphs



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

  Start-->|Task| Docker___Apt___Install_extra_packages__apt_0[docker   apt   install extra packages  apt <br>When: **docker extra packages is defined and docker extra<br>packages   length   0**]:::task
  Docker___Apt___Install_extra_packages__apt_0-->|Task| Docker___Apt___Install_ansible_extra_packages__apt_1[docker   apt   install ansible extra packages  apt<br><br>When: **docker os release in docker ansible extra<br>packages**]:::task
  Docker___Apt___Install_ansible_extra_packages__apt_1-->|Task| Docker___Apt___Install_base_packages2[docker   apt   install base packages]:::task
  Docker___Apt___Install_base_packages2-->|Task| Docker___Apt___Ensure_keyring_directory_exists3[docker   apt   ensure keyring directory exists]:::task
  Docker___Apt___Ensure_keyring_directory_exists3-->|Task| Docker___Apt___Add_Docker_keyring4[docker   apt   add docker keyring]:::task
  Docker___Apt___Add_Docker_keyring4-->|Task| Docker___Apt___Add_Docker_repository5[docker   apt   add docker repository]:::task
  Docker___Apt___Add_Docker_repository5-->|Task| Docker___Apt___Install_docker_dependencies__apt_6[docker   apt   install docker dependencies  apt ]:::task
  Docker___Apt___Install_docker_dependencies__apt_6-->End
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

  Start-->|Task| Docker___Docker___Start_and_enable_docker0[docker   docker   start and enable docker<br>When: **docker os family     redhat**]:::task
  Docker___Docker___Start_and_enable_docker0-->End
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

  Start-->|Block Start| Docker___system_deps___pkgng0_block_start_0[[docker   system deps   pkgng<br>When: **docker os dist in docker package manager  pkgng <br>**]]:::block
  Docker___system_deps___pkgng0_block_start_0-->|Task| Docker___system_deps___Install_extra_packages__pkgng_0[docker   system deps   install extra packages <br>pkgng <br>When: **docker extra packages is defined and docker extra<br>packages   length   0**]:::task
  Docker___system_deps___Install_extra_packages__pkgng_0-->|Task| Docker___system_deps___Install_system_dependencies__pkgng_1[docker   system deps   install system dependencies<br> pkgng ]:::task
  Docker___system_deps___Install_system_dependencies__pkgng_1-.->|End of Block| Docker___system_deps___pkgng0_block_start_0
  Docker___system_deps___Install_system_dependencies__pkgng_1-->|Block Start| Docker___system_deps___pacman1_block_start_0[[docker   system deps   pacman<br>When: **docker os dist in docker package manager  pacman<br>**]]:::block
  Docker___system_deps___pacman1_block_start_0-->|Task| Docker___system_deps___Install_system_dependencies__pacman_0[docker   system deps   install system dependencies<br> pacman <br>When: **docker extra packages is defined and docker extra<br>packages   length   0**]:::task
  Docker___system_deps___Install_system_dependencies__pacman_0-->|Task| Docker___system_deps___Install_system_dependencies__pacman_1[docker   system deps   install system dependencies<br> pacman ]:::task
  Docker___system_deps___Install_system_dependencies__pacman_1-.->|End of Block| Docker___system_deps___pacman1_block_start_0
  Docker___system_deps___Install_system_dependencies__pacman_1-->|Block Start| Docker___system_deps___apk2_block_start_0[[docker   system deps   apk<br>When: **docker os dist in docker package manager  apk**]]:::block
  Docker___system_deps___apk2_block_start_0-->|Task| Docker___system_deps___Install_system_dependencies__apk_0[docker   system deps   install system dependencies<br> apk <br>When: **docker extra packages is defined and docker extra<br>packages   length   0**]:::task
  Docker___system_deps___Install_system_dependencies__apk_0-->|Task| Docker___system_deps___Install_system_dependencies__apk_1[docker   system deps   install system dependencies<br> apk ]:::task
  Docker___system_deps___Install_system_dependencies__apk_1-.->|End of Block| Docker___system_deps___apk2_block_start_0
  Docker___system_deps___Install_system_dependencies__apk_1-->End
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

  Start-->|Block Start| Docker___Main___Verify_host_requirements0_block_start_0[[docker   main   verify host requirements<br>When: **docker verify host requirements**]]:::block
  Docker___Main___Verify_host_requirements0_block_start_0-->|Task| Docker___Main___Verify_that_host_is_running_supported_operating_system0[docker   main   verify that host is running<br>supported operating system]:::task
  Docker___Main___Verify_that_host_is_running_supported_operating_system0-->|Task| Docker___Main___Verify_that_host_is_running_support_architecture1[docker   main   verify that host is running<br>support architecture]:::task
  Docker___Main___Verify_that_host_is_running_support_architecture1-.->|End of Block| Docker___Main___Verify_host_requirements0_block_start_0
  Docker___Main___Verify_that_host_is_running_support_architecture1-->|Task| Docker___Main___Set_architecture_specific_variables1[docker   main   set architecture specific<br>variables]:::task
  Docker___Main___Set_architecture_specific_variables1-->|Task| Docker___Main___Debug_system_variables2[docker   main   debug system variables]:::task
  Docker___Main___Debug_system_variables2-->|Block Start| Docker___Main___Install_system_packages3_block_start_0[[docker   main   install system packages<br>When: **docker install system packages**]]:::block
  Docker___Main___Install_system_packages3_block_start_0-->|Task| Docker___Main___Set_architecture_specific_packages0[docker   main   set architecture specific packages]:::task
  Docker___Main___Set_architecture_specific_packages0-->|Include task| Docker___Main___Install_system_packages_for_Red_Hat_based_systems_dnf_yml_1[docker   main   install system packages for red<br>hat based systems<br>When: **docker os family     redhat**<br>include_task: dnf yml]:::includeTasks
  Docker___Main___Install_system_packages_for_Red_Hat_based_systems_dnf_yml_1-->|Include task| Docker___Main___Install_system_packages_for_Debian_based_systems_apt_yml_2[docker   main   install system packages for debian<br>based systems<br>When: **docker os family     debian**<br>include_task: apt yml]:::includeTasks
  Docker___Main___Install_system_packages_for_Debian_based_systems_apt_yml_2-->|Include task| Docker___Main___Install_system_packages_for_other_systems_system_deps_yml_3[docker   main   install system packages for other<br>systems<br>When: **docker os family     debian  and   docker os<br>family     redhat**<br>include_task: system deps yml]:::includeTasks
  Docker___Main___Install_system_packages_for_other_systems_system_deps_yml_3-.->|End of Block| Docker___Main___Install_system_packages3_block_start_0
  Docker___Main___Install_system_packages_for_other_systems_system_deps_yml_3-->|Include task| Docker___Main___Start_and_enable_Docker_service_docker_yml_4[docker   main   start and enable docker service<br>When: **docker start and enable**<br>include_task: docker yml]:::includeTasks
  Docker___Main___Start_and_enable_Docker_service_docker_yml_4-->End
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

  Start-->|Task| Docker___Dnf___Install_extra_packages__dnf_0[docker   dnf   install extra packages  dnf <br>When: **docker extra packages is defined and docker extra<br>packages   length   0**]:::task
  Docker___Dnf___Install_extra_packages__dnf_0-->|Task| Docker___Dnf___Install_extra_ansible_packages__dnf_1[docker   dnf   install extra ansible packages  dnf<br><br>When: **docker os dist in docker ansible extra packages**]:::task
  Docker___Dnf___Install_extra_ansible_packages__dnf_1-->|Task| Docker___Dnf___Install_docker_repository__dnf_2[docker   dnf   install docker repository  dnf ]:::task
  Docker___Dnf___Install_docker_repository__dnf_2-->|Task| Docker___Dnf___Fix_releasever_variable_in_repo_for_Amazonlinux3[docker   dnf   fix releasever variable in repo for<br>amazonlinux<br>When: **docker os dist     amazon**]:::task
  Docker___Dnf___Fix_releasever_variable_in_repo_for_Amazonlinux3-->|Task| Docker___Dnf___Install_system_dependencies__dnf_4[docker   dnf   install system dependencies  dnf <br>When: **docker os dist in docker package manager  dnf**]:::task
  Docker___Dnf___Install_system_dependencies__dnf_4-->End
```


## Playbook

```yml
---

- name: Test docker role playbook
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Test jeffpullen.netmaker.docker
      ansible.builtin.include_role:
        name: jeffpullen.netmaker.docker

...

```
## Playbook graph
```mermaid
flowchart TD
  hosts[localhost]-->|Include role| Test_jeffpullen_netmaker_docker_jeffpullen_netmaker_docker_0(test jeffpullen netmaker docker<br>include_role: jeffpullen netmaker docker):::includeRole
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
