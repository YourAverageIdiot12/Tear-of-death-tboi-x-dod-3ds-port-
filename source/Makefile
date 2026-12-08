
TARGET := tear-of-death
BUILD := build
SOURCES := .
DATA :=
INCLUDES :=

ARCH := -march=armv6k -mtune=mpcore -mfloat-abi=hard -mtp=soft

CFLAGS := -g -Wall -O2 -mword-relocations -ffunction-sections $(ARCH)
CFLAGS += $(INCLUDES) -D__3DS__

CXXFLAGS := $(CFLAGS) -fno-rtti -fno-exceptions
ASFLAGS := $(ARCH)

LDFLAGS := -specs=3dsx.specs -g $(ARCH)
LIBS := -lctru

include $(DEVKITPRO)/3ds_rules

