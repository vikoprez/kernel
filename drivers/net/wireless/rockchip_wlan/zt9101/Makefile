# SPDX-License-Identifier: GPL-2.0
# In-tree Kbuild for the ZTop ZT9101 XV20 USB driver (vendor V1.2.1800.20241115).
# Fixed config: USB only, XV20 only, nl80211, firmware read from file,
# AP/adhoc/monitor enabled, soft aggregation and LPS off (vendor defaults).

MODULE_NAME := zt9101_ztopmac_usb
W := $(srctree)/$(src)

ccflags-y += -D'ZT_VERSION="1.2.1800.20241115"'
ccflags-y += -DZT_DEBUG_LEVEL=3
ccflags-y += -DCONFIG_FW_FILE -DCONFIG_ZT9101XV20_SUPPORT -DCONFIG_USB_FLAG
ccflags-y += -DCFG_ENABLE_AP_MODE -DCFG_ENABLE_ADHOC_MODE -DCFG_ENABLE_MONITOR_MODE
ccflags-y += -DZT_WEP_AUTH_ENABLE_WEXT
ccflags-y += -DCONFIG_IOCTL_CFG80211 -DZT_USE_CFG80211_STA_EVENT
ccflags-y += -DCONFIG_LITTLE_ENDIAN -D__linux__
ccflags-y += -O1 -w
ccflags-y += -I$(W)/os -I$(W)/os/linux -I$(W)/os/linux/os_porting
ccflags-y += -I$(W)/os/linux/hif -I$(W)/os/linux/netdev -I$(W)/os/linux/cfg80211
ccflags-y += -I$(W)/os/linux/iw -I$(W)/os/linux/pwr
ccflags-y += -I$(W)/nic -I$(W)/nic/utility -I$(W)/nic/p2p

$(MODULE_NAME)-y += os/linux/hif/usb.o
$(MODULE_NAME)-y += os/linux/os_porting/zt_os_api_mix.o
$(MODULE_NAME)-y += os/linux/os_porting/zt_os_api_lock.o
$(MODULE_NAME)-y += os/linux/os_porting/zt_os_api_sema.o
$(MODULE_NAME)-y += os/linux/os_porting/zt_os_api_thread.o
$(MODULE_NAME)-y += os/linux/os_porting/zt_os_api_timer.o
$(MODULE_NAME)-y += os/linux/os_porting/zt_os_api_file.o
$(MODULE_NAME)-y += os/linux/os_porting/zt_os_api_workqueue.o
$(MODULE_NAME)-y += os/linux/hif/hif.o os/linux/hif/hif_io.o os/linux/hif/cfg_parse.o
$(MODULE_NAME)-y += os/linux/hif/hw_ctrl.o os/linux/hif/fw_download.o os/linux/hif/hif_queue.o
$(MODULE_NAME)-y += os/linux/netdev/ndev_linux.o
$(MODULE_NAME)-y += os/linux/iw/iw.o os/linux/iw/iw_func.o os/linux/proc.o
$(MODULE_NAME)-y += os/linux/cfg80211/zt_cfg80211.o
$(MODULE_NAME)-y += os/android/android_priv_cmd.o
$(MODULE_NAME)-y += os/linux/rx_linux.o os/linux/tx_linux.o
$(MODULE_NAME)-y += nic/p2p/p2p.o nic/p2p/p2p_frame_mgt.o nic/p2p/p2p_proto_mgt.o
$(MODULE_NAME)-y += nic/p2p/p2p_wfd.o nic/p2p/p2p_wowlan.o
$(MODULE_NAME)-y += nic/nic.o nic/nic_io.o nic/rx.o nic/tx.o
$(MODULE_NAME)-y += nic/sec.o nic/sec_arc4.o nic/sec_tkip.o nic/sec_wep.o
$(MODULE_NAME)-y += nic/mlme.o nic/wdn.o nic/scan.o nic/auth.o nic/assoc.o nic/action.o
$(MODULE_NAME)-y += nic/wlan_mgmt.o nic/zt_80211.o nic/ie.o nic/local_config.o
$(MODULE_NAME)-y += nic/hw_info.o nic/mcu_cmd.o nic/lps.o nic/efuse.o
$(MODULE_NAME)-y += nic/utility/zt_que.o nic/utility/zt_msg.o nic/utility/zt_timer.o nic/utility/zt_mix.o
$(MODULE_NAME)-y += nic/ap.o nic/adhoc.o
$(MODULE_NAME)-y += os/linux/pwr/power_hw_rich200.o

obj-$(CONFIG_ZT9101) += $(MODULE_NAME).o
