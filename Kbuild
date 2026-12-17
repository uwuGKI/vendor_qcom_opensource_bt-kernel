KBUILD_EXTRA_SYMBOLS += $(wildcard $(obj)/../wlan/platform/*Module.symvers) $(wildcard $(obj)/../platform-drivers/*Module.symvers)
export BT_ROOT := $(src)
PD_ROOT := $(abspath $(src)/../platform-drivers)
subdir-ccflags-y += -I$(src)/../wlan/platform/inc -I$(src)/../wlan/platform/cnss_utils
export CONFIG_MSM_BT_POWER := m
export CONFIG_BTFM_SLIM := m
# SPDX-License-Identifier: GPL-2.0
LINUXINCLUDE := -I$(PD_ROOT)/include/conn_compat/override_inc -I$(PD_ROOT)/include/conn_compat/override_inc/uapi -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc/uapi $(LINUXINCLUDE)
K618_COMMON_FLAGS := -include $(PD_ROOT)/include/shared_compat/k618_compat.h \
             -include $(PD_ROOT)/include/conn_compat/conn_mm_compat.h \
             -I$(PD_ROOT)/include/shared_compat/include \
             -I$(PD_ROOT)/include/shared_compat/include/uapi \
             -I$(PD_ROOT)/include/shared_compat/arch_arm64_include \
             -I$(PD_ROOT)/include/conn_compat/internal_inc \
             -fno-sanitize=array-bounds -fno-sanitize=local-bounds -Wno-array-bounds \
             -Wno-macro-redefined -Wno-missing-prototypes -Wno-unused-function -Wno-unused-variable \
             -Wno-unused-but-set-variable -Wno-unused-but-set-parameter -Wno-implicit-fallthrough \
             -Wno-format -Wno-enum-conversion -Wno-cast-function-type-strict \
             -Wno-incompatible-pointer-types-discards-qualifiers 
ccflags-y += $(K618_COMMON_FLAGS)
subdir-ccflags-y += $(K618_COMMON_FLAGS)

ifeq ($(CONFIG_MSM_BT_POWER),m)
KBUILD_CPPFLAGS += -DCONFIG_MSM_BT_POWER
endif

ifeq ($(CONFIG_BTFM_SLIM),m)
KBUILD_CPPFLAGS += -DCONFIG_BTFM_SLIM
endif

ifeq ($(CONFIG_I2C_RTC6226_QCA),m)
KBUILD_CPPFLAGS += -DCONFIG_I2C_RTC6226_QCA
endif

ifeq ($(CONFIG_BT_HW_SECURE_DISABLE), y)
KBUILD_CPPFLAGS += -DCONFIG_BT_HW_SECURE_DISABLE
endif

ifeq ($(CONFIG_SLIM_BTFM_CODEC), m)
KBUILD_CPPFLAGS += -DCONFIG_SLIM_BTFM_CODEC
endif
obj-$(CONFIG_MSM_BT_POWER) += pwr/
obj-$(CONFIG_BTFM_SLIM) += slimbus/
obj-$(CONFIG_I2C_RTC6226_QCA) += rtc6226/
obj-$(CONFIG_BTFM_CODEC) += btfmcodec/
obj-$(CONFIG_SLIM_BTFM_CODEC) += slimbus/
