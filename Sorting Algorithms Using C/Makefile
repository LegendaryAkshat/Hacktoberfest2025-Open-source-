# Makefile for sort_runner
CC      ?= gcc
CFLAGS  ?= -O2 -Wall -Wextra -std=c11
BIN     := sort_runner

.PHONY: all build run clean demo help

all: build

build:
	$(CC) $(CFLAGS) sort_runner.c -o $(BIN)

run: build
	@echo "Example: echo \"5 4 2 9 1 5\" | ./$(BIN) --algo quick --stdin --print --verify"
	@echo "         ./$(BIN) --algo heap --size 100000 --verify"

demo: build
	@echo "Running demo with quick sort from stdin:"
	@echo "5 4 2 9 1 5" | ./$(BIN) --algo quick --stdin --print --verify

clean:
	rm -f $(BIN)

help:
	@echo "Targets:"
	@echo "  build  - compile sort_runner"
	@echo "  run    - examples of how to run"
	@echo "  demo   - quick demo using stdin"
	@echo "  clean  - remove binary"
