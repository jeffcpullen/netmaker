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

### [docker](http://example.com/repository/-/tree/main/roles/docker)

### [netclient](http://example.com/repository/-/tree/main/roles/netclient)

### [netmaker](http://example.com/repository/-/tree/main/roles/netmaker)

## Roles vars

# [docker](http://example.com/repository/-/tree/main/roles/docker)
## docker Description:
Configure a host to run the Docker daemon




<details>
<summary><b>🧩 docker Argument Specifications in meta/argument_specs</b></summary>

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


### docker Defaults

**These are static variables with lower priority**

#### docker File: [defaults/main.yml](http://example.com/repository/-/tree/main/roles/docker/defaults/main.yml)

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [docker_verify_host_requirements](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L3)   | bool   | `True` |    
| [docker_install_system_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L4)   | bool   | `True` |    
| [docker_extra_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L8)   | list   | `[]` |    
| [docker_package_state](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L11)   | str   | `present` |    
| [docker_start_and_enable](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L14)   | bool   | `True` |    
| [docker_systemd_state](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L15)   | str   | `started` |    
| [docker_systemd_enabled](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/defaults/main.yml#L16)   | bool   | `True` |    


### docker Vars

**These are variables with higher priority**
#### docker File: [vars/main.yml](http://example.com/repository/-/tree/main/roles/docker/vars/main.yml)

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [docker_docker_os_map](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L4)   | dict   | `{}` |    
| [docker_docker_os_map.Fedora](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L5)   | str   | `fedora` |    
| [docker_docker_os_map.CentOS](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L6)   | str   | `centos` |    
| [docker_docker_os_map.RedHat](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L7)   | str   | `rhel` |    
| [docker_docker_os_map.Amazon](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L8)   | str   | `centos` |    
| [docker_supported_os](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L11)   | list   | `[]` |    
| [docker_supported_os.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L12)   | str   | `CentOS` |    
| [docker_supported_os.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L13)   | str   | `Fedora` |    
| [docker_supported_os.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L14)   | str   | `RedHat` |    
| [docker_supported_os.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L15)   | str   | `Amazon` |    
| [docker_supported_os.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L16)   | str   | `Archlinux` |    
| [docker_supported_os.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L17)   | str   | `FreeBSD` |    
| [docker_supported_os.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L18)   | str   | `Alpine` |    
| [docker_supported_os.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L19)   | str   | `Debian` |    
| [docker_supported_os.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L20)   | str   | `Ubuntu` |    
| [docker_package_manager](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L22)   | dict   | `{}` |    
| [docker_package_manager.dnf](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L23)   | list   | `[]` |    
| [docker_package_manager.dnf.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L24)   | str   | `CentOS` |    
| [docker_package_manager.dnf.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L25)   | str   | `Fedora` |    
| [docker_package_manager.dnf.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L26)   | str   | `RedHat` |    
| [docker_package_manager.dnf.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L27)   | str   | `Amazon` |    
| [docker_package_manager.pacman](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L28)   | list   | `[]` |    
| [docker_package_manager.pacman.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L29)   | str   | `Archlinux` |    
| [docker_package_manager.pkgng](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L30)   | list   | `[]` |    
| [docker_package_manager.pkgng.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L31)   | str   | `FreeBSD` |    
| [docker_package_manager.apk](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L32)   | list   | `[]` |    
| [docker_package_manager.apk.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L33)   | str   | `Alpine` |    
| [docker_package_manager.apt](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L34)   | list   | `[]` |    
| [docker_package_manager.apt.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L35)   | str   | `Debian` |    
| [docker_package_manager.apt.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L36)   | str   | `Ubuntu` |    
| [docker_package_deps](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L39)   | dict   | `{}` |    
| [docker_package_deps.CentOS](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L40)   | list   | `[]` |    
| [docker_package_deps.CentOS.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L41)   | str   | `wget` |    
| [docker_package_deps.CentOS.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L42)   | str   | `git` |    
| [docker_package_deps.CentOS.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L43)   | str   | `wireguard-tools` |    
| [docker_package_deps.CentOS.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L44)   | str   | `jq` |    
| [docker_package_deps.CentOS.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L45)   | str   | `bind-utils` |    
| [docker_package_deps.CentOS.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L46)   | str   | `docker-ce` |    
| [docker_package_deps.CentOS.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L47)   | str   | `docker-ce-cli` |    
| [docker_package_deps.CentOS.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L48)   | str   | `containerd.io` |    
| [docker_package_deps.CentOS.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L49)   | str   | `docker-buildx-plugin` |    
| [docker_package_deps.CentOS.9](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L50)   | str   | `docker-compose-plugin` |    
| [docker_package_deps.CentOS.10](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L51)   | str   | `grep` |    
| [docker_package_deps.CentOS.11](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L52)   | str   | `gawk` |    
| [docker_package_deps.Amazon](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L53)   | list   | `[]` |    
| [docker_package_deps.Amazon.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L54)   | str   | `git` |    
| [docker_package_deps.Amazon.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L55)   | str   | `wireguard-tools` |    
| [docker_package_deps.Amazon.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L56)   | str   | `bind-utils` |    
| [docker_package_deps.Amazon.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L57)   | str   | `jq` |    
| [docker_package_deps.Amazon.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L58)   | str   | `docker` |    
| [docker_package_deps.Amazon.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L59)   | str   | `grep` |    
| [docker_package_deps.Amazon.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L60)   | str   | `gawk` |    
| [docker_package_deps.Fedora](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L61)   | list   | `[]` |    
| [docker_package_deps.Fedora.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L62)   | str   | `wget` |    
| [docker_package_deps.Fedora.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L63)   | str   | `git` |    
| [docker_package_deps.Fedora.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L64)   | str   | `wireguard-tools` |    
| [docker_package_deps.Fedora.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L65)   | str   | `bind-utils` |    
| [docker_package_deps.Fedora.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L66)   | str   | `jq` |    
| [docker_package_deps.Fedora.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L67)   | str   | `docker-ce` |    
| [docker_package_deps.Fedora.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L68)   | str   | `docker-ce-cli` |    
| [docker_package_deps.Fedora.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L69)   | str   | `containerd.io` |    
| [docker_package_deps.Fedora.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L70)   | str   | `docker-buildx-plugin` |    
| [docker_package_deps.Fedora.9](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L71)   | str   | `docker-compose-plugin` |    
| [docker_package_deps.Fedora.10](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L72)   | str   | `grep` |    
| [docker_package_deps.Fedora.11](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L73)   | str   | `gawk` |    
| [docker_package_deps.RedHat](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L74)   | list   | `[]` |    
| [docker_package_deps.RedHat.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L75)   | str   | `wget` |    
| [docker_package_deps.RedHat.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L76)   | str   | `git` |    
| [docker_package_deps.RedHat.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L77)   | str   | `wireguard-tools` |    
| [docker_package_deps.RedHat.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L78)   | str   | `jq` |    
| [docker_package_deps.RedHat.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L79)   | str   | `bind-utils` |    
| [docker_package_deps.RedHat.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L80)   | str   | `docker-ce` |    
| [docker_package_deps.RedHat.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L81)   | str   | `docker-ce-cli` |    
| [docker_package_deps.RedHat.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L82)   | str   | `containerd.io` |    
| [docker_package_deps.RedHat.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L83)   | str   | `docker-buildx-plugin` |    
| [docker_package_deps.RedHat.9](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L84)   | str   | `docker-compose-plugin` |    
| [docker_package_deps.RedHat.10](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L85)   | str   | `grep` |    
| [docker_package_deps.RedHat.11](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L86)   | str   | `gawk` |    
| [docker_package_deps.Archlinux](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L87)   | list   | `[]` |    
| [docker_package_deps.Archlinux.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L88)   | str   | `git` |    
| [docker_package_deps.Archlinux.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L89)   | str   | `wireguard-tools` |    
| [docker_package_deps.Archlinux.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L90)   | str   | `dnsutils` |    
| [docker_package_deps.Archlinux.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L91)   | str   | `jq` |    
| [docker_package_deps.Archlinux.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L92)   | str   | `docker.io` |    
| [docker_package_deps.Archlinux.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L93)   | str   | `docker-compose` |    
| [docker_package_deps.Archlinux.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L94)   | str   | `grep` |    
| [docker_package_deps.Archlinux.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L95)   | str   | `gawk` |    
| [docker_package_deps.FreeBSD](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L96)   | list   | `[]` |    
| [docker_package_deps.FreeBSD.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L97)   | str   | `git` |    
| [docker_package_deps.FreeBSD.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L98)   | str   | `wireguard` |    
| [docker_package_deps.FreeBSD.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L99)   | str   | `wget` |    
| [docker_package_deps.FreeBSD.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L100)   | str   | `jq` |    
| [docker_package_deps.FreeBSD.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L101)   | str   | `docker.io` |    
| [docker_package_deps.FreeBSD.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L102)   | str   | `docker-compose` |    
| [docker_package_deps.FreeBSD.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L103)   | str   | `grep` |    
| [docker_package_deps.FreeBSD.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L104)   | str   | `gawk` |    
| [docker_package_deps.Alpine](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L105)   | str   | `<multiline value: folded_strip>` |    
| [docker_package_deps.Debian](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L113)   | list   | `[]` |    
| [docker_package_deps.Debian.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L114)   | str   | `git` |    
| [docker_package_deps.Debian.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L115)   | str   | `wireguard-tools` |    
| [docker_package_deps.Debian.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L116)   | str   | `dnsutils` |    
| [docker_package_deps.Debian.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L117)   | str   | `jq` |    
| [docker_package_deps.Debian.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L118)   | str   | `docker-ce` |    
| [docker_package_deps.Debian.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L119)   | str   | `docker-ce-cli` |    
| [docker_package_deps.Debian.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L120)   | str   | `containerd.io` |    
| [docker_package_deps.Debian.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L121)   | str   | `docker-buildx-plugin` |    
| [docker_package_deps.Debian.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L122)   | str   | `docker-compose-plugin` |    
| [docker_package_deps.Debian.9](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L123)   | str   | `grep` |    
| [docker_package_deps.Debian.10](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L124)   | str   | `gawk` |    
| [docker_package_deps.Ubuntu](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L125)   | list   | `[]` |    
| [docker_package_deps.Ubuntu.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L126)   | str   | `git` |    
| [docker_package_deps.Ubuntu.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L127)   | str   | `wireguard-tools` |    
| [docker_package_deps.Ubuntu.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L128)   | str   | `dnsutils` |    
| [docker_package_deps.Ubuntu.3](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L129)   | str   | `jq` |    
| [docker_package_deps.Ubuntu.4](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L130)   | str   | `docker-ce` |    
| [docker_package_deps.Ubuntu.5](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L131)   | str   | `docker-ce-cli` |    
| [docker_package_deps.Ubuntu.6](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L132)   | str   | `containerd.io` |    
| [docker_package_deps.Ubuntu.7](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L133)   | str   | `docker-buildx-plugin` |    
| [docker_package_deps.Ubuntu.8](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L134)   | str   | `docker-compose-plugin` |    
| [docker_package_deps.Ubuntu.9](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L135)   | str   | `grep` |    
| [docker_package_deps.Ubuntu.10](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L136)   | str   | `gawk` |    
| [docker_ansible_extra_packages](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L140)   | dict   | `{}` |    
| [docker_ansible_extra_packages.noble](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L141)   | list   | `[]` |    
| [docker_ansible_extra_packages.noble.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L142)   | str   | `python3-packaging` |    
| [docker_ansible_extra_packages.noble.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L143)   | str   | `which` |    
| [docker_ansible_extra_packages.bookworm](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L144)   | list   | `[]` |    
| [docker_ansible_extra_packages.bookworm.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L145)   | str   | `python3-packaging` |    
| [docker_ansible_extra_packages.bookworm.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L146)   | str   | `which` |    
| [docker_ansible_extra_packages.bullseye](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L147)   | list   | `[]` |    
| [docker_ansible_extra_packages.bullseye.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L148)   | str   | `python3-packaging` |    
| [docker_ansible_extra_packages.bullseye.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L150)   | str   | `debianutils` |    
| [docker_ansible_extra_packages.CentOS](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L151)   | list   | `[]` |    
| [docker_ansible_extra_packages.CentOS.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L152)   | str   | `dnf-plugins-core` |    
| [docker_ansible_extra_packages.CentOS.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L153)   | str   | `which` |    
| [docker_ansible_extra_packages.Fedora](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L154)   | list   | `[]` |    
| [docker_ansible_extra_packages.Fedora.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L155)   | str   | `dnf-plugins-core` |    
| [docker_ansible_extra_packages.Fedora.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L156)   | str   | `which` |    
| [docker_ansible_extra_packages.RedHat](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L157)   | list   | `[]` |    
| [docker_ansible_extra_packages.RedHat.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L158)   | str   | `dnf-plugins-core` |    
| [docker_ansible_extra_packages.RedHat.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L159)   | str   | `which` |    
| [docker_ansible_extra_packages.Amazon](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L160)   | list   | `[]` |    
| [docker_ansible_extra_packages.Amazon.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L161)   | str   | `dnf-plugins-core` |    
| [docker_ansible_extra_packages.Amazon.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/docker/vars/main.yml#L162)   | str   | `which` |    

# [netclient](http://example.com/repository/-/tree/main/roles/netclient)
## netclient Description:
Configure a host to install and join netclient




<details>
<summary><b>🧩 netclient Argument Specifications in meta/argument_specs</b></summary>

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


### netclient Defaults

**These are static variables with lower priority**

#### netclient File: [defaults/main.yml](http://example.com/repository/-/tree/main/roles/netclient/defaults/main.yml)

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [netclient_token](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L2)   | NoneType   | `None` |    
| [netclient_install_method](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L3)   | str   | `package` |    
| [netclient_package_state](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L6)   | str   | `present` |    
| [netclient_debian_keyrings_dir](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L7)   | str   | `/usr/share/keyrings` |    
| [netclient_key_install_force](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L8)   | bool   | `False` |    
| [netclient_docker_directory](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L12)   | str   | `/root/netclient` |    
| [netclient_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L13)   | str   | `root` |    
| [netclient_group](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L14)   | str   | `root` |    
| [netclient_endpoint_ip](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L16)   | str   | `{{ ansible_default_ipv4.address ¦ default(ansible_all_ipv4_addresses[0]) }}` |    
| [netclient_host_name](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L18)   | str   | `{{ ansible_hostname }}` |    
| [netclient_static_host](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/defaults/main.yml#L19)   | bool   | `False` |    


### netclient Vars

**These are variables with higher priority**
#### netclient File: [vars/main.yml](http://example.com/repository/-/tree/main/roles/netclient/vars/main.yml)

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [netclient_package_supported_families](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/vars/main.yml#L3)   | list   | `[]` |    
| [netclient_package_supported_families.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/vars/main.yml#L4)   | str   | `Debian` |    
| [netclient_package_supported_families.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netclient/vars/main.yml#L5)   | str   | `RedHat` |    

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
| [netmaker_server_broker_endpoint](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L104)   | str   | `ws://mq:1883` |    
| [netmaker_verbosity](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L105)   | int   | `1` |    
| [netmaker_debug](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L106)   | str   | `off` |    
| [netmaker_rest_backend](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L107)   | str   | `on` |    
| [netmaker_disable_remote_ip_check](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L108)   | str   | `off` |    
| [netmaker_telemetry](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L109)   | str   | `on` |    
| [netmaker_auth_provider](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L110)   | NoneType   | `None` |    
| [netmaker_client_id](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L111)   | NoneType   | `None` |    
| [netmaker_client_secret](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L112)   | NoneType   | `None` |    
| [netmaker_azure_tenant](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L113)   | NoneType   | `None` |    
| [netmaker_oidc_issuer](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L114)   | NoneType   | `None` |    
| [netmaker_exporter_api_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L115)   | int   | `8085` |    
| [netmaker_jwt_validity_duration](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L116)   | int   | `43200` |    
| [netmaker_rac_restrict_to_single_network](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L117)   | str   | `false` |    
| [netmaker_caching_enabled](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L118)   | str   | `true` |    
| [netmaker_endpoint_detection](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L119)   | str   | `true` |    
| [netmaker_smtp_host](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L120)   | str   | `smtp.gmail.com` |    
| [netmaker_smtp_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L121)   | int   | `587` |    
| [netmaker_email_sender_address](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L122)   | NoneType   | `None` |    
| [netmaker_email_sender_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L123)   | NoneType   | `None` |    
| [netmaker_email_sender_password](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L124)   | NoneType   | `None` |    
| [netmaker_database](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L127)   | str   | `sqlite` |    
| [netmaker_sql_host](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L129)   | NoneType   | `None` |    
| [netmaker_sql_port](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L130)   | int   | `5432` |    
| [netmaker_sql_db](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L132)   | NoneType   | `None` |    
| [netmaker_sql_user](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L133)   | str   | `netmaker` |    
| [netmaker_sql_pass](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L135)   | NoneType   | `None` |    
| [netmaker_sql_ssl_mode](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L137)   | str   | `verify-full` |    
| [netmaker_repo_base](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L145)   | str   | `https://raw.githubusercontent.com/gravitl/netmaker/` |    
| [netmaker_repo_branch](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L146)   | str   | `master` |    
| [netmaker_repo](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L147)   | str   | `{{ netmaker_repo_base }}/{{ netmaker_repo_branch }}` |    
| [netmaker_configs](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L151)   | list   | `[]` |    
| [netmaker_configs.0](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L152)   | dict   | `{}` |    
| [netmaker_configs.0.name](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L152)   | str   | `default_env` |    
| [netmaker_configs.0.dest](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L153)   | str   | `{{ netmaker_dir['path'] }}/netmaker.default.env` |    
| [netmaker_configs.0.source](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L154)   | str   | `{{ netmaker_repo }}/scripts/netmaker.default.env` |    
| [netmaker_configs.0.pro_only](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L155)   | bool   | `False` |    
| [netmaker_configs.1](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L156)   | dict   | `{}` |    
| [netmaker_configs.1.name](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L156)   | str   | `mosquitto_conf` |    
| [netmaker_configs.1.dest](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L157)   | str   | `{{ netmaker_dir['path'] }}/mosquitto.conf` |    
| [netmaker_configs.1.source](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L158)   | str   | `{{ netmaker_repo }}/docker/mosquitto.conf` |    
| [netmaker_configs.1.pro_only](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L159)   | bool   | `False` |    
| [netmaker_configs.2](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L160)   | dict   | `{}` |    
| [netmaker_configs.2.name](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L160)   | str   | `wait_sh` |    
| [netmaker_configs.2.dest](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L161)   | str   | `{{ netmaker_dir['path'] }}/wait.sh` |    
| [netmaker_configs.2.source](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L162)   | str   | `{{ netmaker_repo }}/docker/wait.sh` |    
| [netmaker_configs.2.mode](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L163)   | str   | `0750` |    
| [netmaker_configs.2.pro_only](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L164)   | bool   | `False` |    
| [netmaker_install_yq_binary](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L167)   | bool   | `True` |    
| [netmaker_install_netmaker](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L168)   | bool   | `True` |    
| [netmaker_install_netclient](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/defaults/main.yml#L169)   | bool   | `True` |    


### netmaker Vars

**These are variables with higher priority**
#### netmaker File: [vars/main.yml](http://example.com/repository/-/tree/main/roles/netmaker/vars/main.yml)

| Var          | Type         | Value       |
|--------------|--------------|-------------|
| [netmaker_yq_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L4)   | str   | `https://github.com/mikefarah/yq/releases/download` |    
| [netmaker_yq_dest](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L5)   | str   | `/usr/bin/yq` |    
| [netmaker_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L8)   | str   | `https://github.com/gravitl/netmaker/releases/download` |    
| [netmaker_nmctl_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L9)   | str   | `/usr/bin/nmctl` |    
| [netmaker_nc_downloads](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L10)   | str   | `https://github.com/gravitl/netclient/releases/download` |    
| [netmaker_nc_path](https://gitlab.com/jeffpullen/netmaker/-/blob/main/roles/netmaker/vars/main.yml#L11)   | str   | `{{ netmaker_dir['path'] }}/netclient` |    

## Metadata

- **Repository**: [Repository](http://example.com/repository)

- **Documentation**: [Documentation](http://docs.example.com)

- **Homepage**: [Homepage](http://example.com)

- **Issues**: [Issues](http://example.com/issue/tracker)

<!-- DOCSIBLE END -->
