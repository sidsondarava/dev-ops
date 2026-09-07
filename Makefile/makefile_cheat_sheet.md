```markdown
# Makefile Cheat Sheet

A concise reference guide for writing and maintaining Makefiles, from basic syntax to production templates.

---

## 1. Core Syntax & Mental Model

```makefile
target: prerequisites
	recipe

```

* **Target**: Name of the file being generated (or an action name).
* **Prerequisites**: Files or targets that must exist/be updated before executing the recipe.
* **Recipe**: Shell commands to execute.
* **Tab Warning**: Every recipe line **must** start with a real Tab (`\t`), not spaces.

---

## 2. Automatic Variables

| Variable | Meaning | Example |
| --- | --- | --- |
| `$@` | The file name of the target | `app: main.o` → `$@` is `app` |
| `$<` | The first prerequisite | `%.o: %.c` → `$<` is the matching `.c` file |
| `$^` | All prerequisites (duplicates removed) | `$(TARGET): $(OBJS)` → `$^` is all `.o` files |
| `$?` | Prerequisites newer than the target | Great for selective archive updates |
| `$*` | Stem matching a pattern rule `%` | In `foo.o: foo.c`, `$*` evaluates to `foo` |

---

## 3. Assignment Operators

| Operator | Flavor | Behavior |
| --- | --- | --- |
| `:=` | Simple expansion | Evaluates value **immediately** at definition time |
| `=` | Recursive expansion | Evaluates value **lazily** whenever used |
| `?=` | Conditional set | Sets value only if variable is **not already defined** |
| `+=` | Append | Appends text to existing variable (adds space automatically) |

```makefile
# Example
CC := gcc
CFLAGS ?= -Wall -O2
CFLAGS += -g

```

---

## 4. Special Targets & Prefixes

### `.PHONY`

Prevents conflicts if a directory or file shares the same name as a target:

```makefile
.PHONY: all clean run test

```

### Recipe Prefixes

* `@` → Suppresses command echo before running:
```makefile
run:
	@echo "Running app..."
	@./app

```


* `-` → Ignores errors (continues execution even if command exits with non-zero):
```makefile
clean:
	-rm -rf build/

```



---

## 5. Built-in Functions

```makefile
# 1. Collect files matching pattern
SRCS := $(wildcard src/*.c)

# 2. String substitution (replace .c with .o)
OBJS := $(patsubst src/\%.c, obj/\%.o, $(SRCS))
# Or shortcut substitution:
OBJS := $(SRCS:.c=.o)

# 3. Shell execution
GIT_COMMIT := $(shell git rev-parse --short HEAD)

```

---

## 6. Production C/C++ Makefile Template

Includes source scanning, object directories, and automatic header dependency generation (`.d` files):

```makefile
CC       := gcc
CFLAGS   := -Wall -Wextra -O2 -MMD -MP
SRC_DIR  := src
OBJ_DIR  := obj
BIN_DIR  := bin
TARGET   := $(BIN_DIR)/app

SRCS     := $(wildcard$(SRC_DIR)/*.c)
OBJS     := $(patsubst$(SRC_DIR)/%.c, $(OBJ_DIR)/\%.o, $(SRCS))
DEPS     := $(OBJS:.o=.d)

.PHONY: all clean run

all: $(TARGET)

$(TARGET): $(OBJS) \vert{}$(BIN_DIR)
	$(CC)$(CFLAGS) -o $@ $^

$(OBJ_DIR)/%.o: $(SRC_DIR)/\%.c \vert{}$(OBJ_DIR)
	$(CC)$(CFLAGS) -c $< -o$@

$(BIN_DIR)$(OBJ_DIR):
	mkdir -p $@

# Include auto-generated dependency files (tracks header changes)
-include $(DEPS)

run: $(TARGET)
	@./$(TARGET)

clean:
	rm -rf $(OBJ_DIR)$(BIN_DIR)

```

---

## 7. CLI Debugging Flags

```bash
# Dry run: print recipes without running them
make -n

# Explain why a target is being rebuilt
make --debug=v

# Trace execution line-by-line
make --trace

# Run specific target using custom file
make -f CustomMakefile target_name

# Parallel execution across N cores
make -j4

```