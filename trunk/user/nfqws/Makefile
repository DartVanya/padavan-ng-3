
all:
ifeq ($(CONFIG_FIRMWARE_INCLUDE_NFQWS),y)
	$(MAKE) -C zapret all
endif
ifeq ($(CONFIG_FIRMWARE_INCLUDE_NFQWS2),y)
	$(MAKE) -C zapret2 all
endif

clean:
	( for i in zapret zapret2; do \
		if [ -d $$i ]; then \
			$(MAKE) -C $$i clean; \
		fi; \
	done )

romfs:
	$(ROMFSINST) -p +x /usr/bin/zapret.sh
	$(ROMFSINST) -d config/zapret /usr/share/zapret
ifeq ($(CONFIG_FIRMWARE_INCLUDE_NFQWS),y)
	$(ROMFSINST) -d config/strategy /usr/share/zapret
	$(MAKE) -C zapret romfs
endif
ifeq ($(CONFIG_FIRMWARE_INCLUDE_NFQWS2),y)
	$(ROMFSINST) -d config/strategy2 /usr/share/zapret
	$(ROMFSINST) -d config/zapret2/lua/blobs.lua /usr/share/zapret/lua/blobs.lua
	$(ROMFSINST) -d config/zapret2/lua/quic-upgrade.lua /usr/share/zapret/lua/quic-upgrade.lua
	$(ROMFSINST) -d config/zapret2/lua/wssize-compensate.lua /usr/share/zapret/lua/wssize-compensate.lua
	$(ROMFSINST) -d config/zapret2/lua/wssize-retry.lua /usr/share/zapret/lua/wssize-retry.lua
	$(ROMFSINST) -d config/zapret2/lua/zapret-antidpi.lua /usr/share/zapret/lua/zapret-antidpi.lua
	$(ROMFSINST) -d config/zapret2/lua/zapret-lib.lua /usr/share/zapret/lua/zapret-lib.lua
ifneq ($(CONFIG_FIRMWARE_INCLUDE_NFQWS),y)
	$(ROMFSINST) -d config/strategy2/strategy9 /usr/share/zapret/strategy
	$(ROMFSINST) -d config/strategy2/strategy5 /usr/share/zapret/strategy0
	$(ROMFSINST) -d config/strategy2/strategy6 /usr/share/zapret/strategy1
	$(ROMFSINST) -d config/strategy2/strategy7 /usr/share/zapret/strategy2
	$(ROMFSINST) -d config/strategy2/strategy8 /usr/share/zapret/strategy3
	$(ROMFSINST) -d config/strategy2/strategy9 /usr/share/zapret/strategy4
endif
	$(MAKE) -C zapret2 romfs
endif
