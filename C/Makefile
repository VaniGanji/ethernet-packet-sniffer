# Ethernet packet sniffer (C implementation)
TARGET   := ethernet_packet_sniffer
SRC      := $(wildcard src/*.c)

PREFIX   ?= /usr/local
BINDIR   ?= $(PREFIX)/bin

CFLAGS   ?= -O2
CFLAGS   += -Wall -Wextra -pthread
CPPFLAGS += -Iinclude
LDLIBS   += -lpcap -pthread

all: $(TARGET)

$(TARGET): $(SRC) $(wildcard include/*.h)
	$(CC) $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) $(SRC) -o $@ $(LDLIBS)

install: $(TARGET)
	install -d $(DESTDIR)$(BINDIR)
	install -m 0755 $(TARGET) $(DESTDIR)$(BINDIR)/

clean:
	rm -f $(TARGET)

.PHONY: all install clean
