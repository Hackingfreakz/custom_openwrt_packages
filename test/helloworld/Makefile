CC = gcc
INCLUDE_DIR = include 
CFLAGS = -Wall
DEPS = $(wildcard ./$(INCLUDE_DIR)/*.h)
SRC = $(wildcard *.c)
OBJ = $(patsubst %.c, %.o, $(SRC))
all: helloworld
%.o : %.c $(DEPS)
	$(CC) -c -o $@ $< $(CFLAGS)

helloworld: $(OBJ) 
	$(CC) -o $@ $^
clean:
	rm -rf *.o 
print:
	@echo "CC: $(CC)"
	@echo "INCLUDE_DIR: $(INCLUDE_DIR)"
	@echo "DEPS: $(DEPS)"
	@echo "SRC: $(SRC)"
	@echo "OBJ: $(OBJ)"
	@echo "\$@ = $@"
	@echo "\$^ = $^"
	@echo "\$< = $<"
