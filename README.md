# Linux Shell Scripts Repository

Rocky Linux 8.x 및 일반 Linux 환경에서 사용 가능한  
네트워크, 보안, 스토리지 자동화 쉘 스크립트 모음입니다.

---

## 📁 Directory Structure

### networking/
- set_static_ip.sh → nmcli 기반 IP 설정 자동화
- bonding_active_standby.sh → Active-Standby Bonding 구성
- firewall_reload.sh → iptables/nftables 재적용 스크립트

### storage/
- raid1_setup.sh → mdadm 기반 RAID1 구성
- lvm_extend.sh → LVM PV/VG/LV 확장 자동화
- mount_checker.sh → 마운트 상태 점검 스크립트

### security/
- disable_root_login.sh → sshd_config에서 PermitRootLogin=no 적용
- ssh_hardening.sh → SSH 기본 보안 설정 자동화
- iptables_apply.sh → iptables 규칙 초기화 및 적용
- auditd_setup.sh → auditd 설치 및 활성화 스크립트

### system/
- service_status_all.sh → 주요 서비스 상태 일괄 확인
- resource_monitor.sh → CPU/메모리/디스크 사용률 확인

---

## 🛠 How to Use

