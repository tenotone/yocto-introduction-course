CROSS_COMPILE ?=
CC = $(CROSS_COMPILE)gcc
READELF := $(CROSS_COMPILE)readelf

CFLAGS ?=  -O2 -g
WARNINGS = -Wall -Wextra -Wpedantic 
PICFLAGS = -fPIC 

TARGET := hello
LIBRARY := libmessage.so
OBJECTS := main.o message.o

LDFLAGS = -Wl,-rpath,'$$ORIGIN'

.PHONY: all clean

all: $(TARGET) $(LIBRARY)

$(TARGET): main.o $(LIBRARY)
	$(CC) $(LDFLAGS) -o $@ main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

$(LIBRARY): message.o
	$(CC) $(LDFLAGS) -shared -Wl,-soname,$(LIBRARY) -o $@ $^ $(LDLIBS)

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

message.o: message.c message.h
	$(CC) $(CFLAGS) $(WARNINGS) $(PICFLAGS) -c -o $@ $<

inspect: all
	file $(TARGET) $(LIBRARY)
	$(READELF) -d $(TARGET)

clean:
	$(RM) $(TARGET) $(LIBRARY) $(OBJECTS)
