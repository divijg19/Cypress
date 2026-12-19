# CS50C - CS50x 2026
#
# Every Week_*/*.c is a standalone program, built next to its source and
# linked against libcs50. Tool targets wrap the CS50 toolchain.
#
#   make                       this help
#   make all                   build every program
#   make hello                 build one program
#   make run hello             build and run one program
#   make debug hello           debug50 if installed, else gdb
#   make valgrind hello        memcheck one program
#   make style [hello]         style50 diff
#   make check hello           check50 cs50/problems/2026/x/hello
#   make submit hello          build -> style50 -> check50 -> submit50
#   make submit mario/less     nested problem slug

CC := clang

# libcs50 (header + static archive)
CS50_ROOT ?= ../libcs50
CS50_INC  := $(CS50_ROOT)/build/include
CS50_LIB  := $(CS50_ROOT)/build/lib/libcs50.a
CS50_SRC  := $(wildcard $(CS50_ROOT)/src/cs50.c $(CS50_ROOT)/src/cs50.h)

# CS50x 2026 problem slug: PROBLEM=mario/less -> cs50/problems/2026/x/mario/less
YEAR    ?= 2026
PROBLEM ?=
SLUG    ?= $(if $(PROBLEM),cs50/problems/$(YEAR)/x/$(PROBLEM),)

# flags
WERROR   ?= -Werror
CPPFLAGS := -I$(CS50_INC)
CFLAGS   := -std=c11 -g -Wall -Wextra $(WERROR) -MMD -MP
LDLIBS   := $(CS50_LIB) -lm

# sources and programs
SRCS := $(wildcard Week_*/*.c)
BINS := $(SRCS:.c=)

# dependency files live in .deps/ so the Week folders stay clean
DEPDIR := .deps
DEPS   := $(addprefix $(DEPDIR)/,$(subst /,_,$(SRCS:.c=.d)))

# the one program being worked on
PROG ?=
ARGS ?=

# positional shorthand: make submit hello, make check mario/less
VERBS    := run debug valgrind style style-score format check check-local submit
RESERVED := $(VERBS) all clean help env setup rebuild libcs50 man cs50-functions FORCE

_verb := $(firstword $(MAKECMDGOALS))
_arg  := $(word 2,$(MAKECMDGOALS))

ifneq ($(filter $(_verb),$(VERBS)),)
  ifneq ($(word 3,$(MAKECMDGOALS)),)
    $(error one argument at a time: make $(_verb) $(_arg))
  endif
endif

# program verbs: the argument must name a program
ifneq ($(filter $(_verb),run debug valgrind style style-score format),)
  ifneq ($(_arg),)
    ifeq ($(filter $(_arg),$(BINS) $(notdir $(BINS))),)
      $(error unknown program '$(_arg)'; see make help)
    endif
    ifeq ($(PROG),)
      PROG := $(_arg)
    endif
  endif
endif

# problem verbs: an argument is a program if it names one, else a slug
ifneq ($(filter $(_verb),check check-local submit),)
  ifneq ($(_arg),)
    ifneq ($(filter $(_arg),$(RESERVED)),)
    else ifneq ($(filter $(_arg),$(BINS) $(notdir $(BINS))),)
      ifeq ($(PROG),)
        PROG := $(_arg)
      endif
    else
      ifeq ($(PROBLEM),)
        PROBLEM := $(_arg)
      endif
      $(eval $(_arg): ; @:)
    endif
  endif
endif

# PROBLEM=hello selects Week_2/hello too, when unambiguous
ifeq ($(PROG),)
  ifeq ($(filter /,$(PROBLEM)),)
    ifneq ($(filter $(PROBLEM),$(notdir $(BINS))),)
      PROG := $(PROBLEM)
    endif
  endif
endif

# PROG=hello -> Week_2/hello
BIN := $(PROG:.c=)
ifneq ($(BIN),)
  ifeq ($(notdir $(BIN)),$(BIN))
    _matches := $(filter %/$(BIN),$(BINS))
    ifneq ($(_matches),)
      BIN := $(firstword $(_matches))
    endif
  endif
endif

# and PROG=hello implies PROBLEM=hello
ifeq ($(PROBLEM),)
  PROBLEM := $(notdir $(BIN))
endif

STYLE_FILES ?= $(if $(BIN),$(BIN).c,$(SRCS))

# bare program names: make hello builds Week_2/hello
PROGRAM_ALIASES := $(filter-out $(RESERVED),$(notdir $(BINS)))
$(foreach b,$(PROGRAM_ALIASES),$(eval $(b): $(filter %/$(b),$(BINS)); @:))
.PHONY: $(PROGRAM_ALIASES)

# tools
TOOLS    := clang style50 check50 submit50 debug50 gdb valgrind man clang-format
ENV_VARS := CC CS50_ROOT CS50_INC CS50_LIB YEAR PROBLEM SLUG PROG BIN

# fail early, but only when the requested goal needs it
ifneq ($(filter run debug valgrind,$(MAKECMDGOALS)),)
  ifeq ($(BIN),)
    $(error set PROG=..., e.g. make run hello)
  endif
endif
ifneq ($(filter check check-local submit,$(MAKECMDGOALS)),)
  ifeq ($(SLUG),)
    $(error set PROBLEM=... (or SLUG=cs50/problems/2026/x/hello))
  endif
endif
ifeq ($(filter format,$(MAKECMDGOALS)),)
else ifeq ($(BIN),)
  $(error set PROG=..., e.g. make format hello)
endif

.DEFAULT_GOAL := help
.DELETE_ON_ERROR:
MAKEFLAGS += --no-print-directory

.PHONY: all clean help run debug valgrind style style-score format \
        check check-local submit libcs50 man cs50-functions env setup \
        rebuild FORCE

all: $(BINS)

# one executable per source file
$(BINS): %: %.c $(CS50_LIB) | $(DEPDIR)
	$(CC) $(CPPFLAGS) $(CFLAGS) -MF $(DEPDIR)/$(subst /,_,$*).d $< $(LDLIBS) -o $@

$(DEPDIR):
	mkdir -p $@

# build libcs50 on demand if the archive is missing or older than its source
$(CS50_LIB): $(CS50_SRC)
	$(MAKE) -C $(CS50_ROOT)

libcs50:
	$(MAKE) -C $(CS50_ROOT)

-include $(DEPS)

# build one week: make week1
week%: FORCE
	@test -n "$*" || { echo 'usage: make week1'; exit 2; }
	$(MAKE) $(filter Week_$*/%,$(BINS))

rebuild:
	$(MAKE) clean
	$(MAKE) all

# one program: make run hello ARGS=...
run: $(BIN)
	./$(BIN) $(ARGS)

debug: $(BIN)
	@if command -v debug50 >/dev/null 2>&1; then debug50 $(BIN); else gdb -q --args $(BIN) $(ARGS); fi

VGFLAGS ?= --leak-check=full --show-leak-kinds=all --track-origins=yes --error-exitcode=1

valgrind: $(BIN)
	valgrind $(VGFLAGS) ./$(BIN) $(ARGS)

%.run: %
	./$* $(ARGS)

%.debug: %
	@if command -v debug50 >/dev/null 2>&1; then debug50 $*; else gdb -q --args $* $(ARGS); fi

%.valgrind: %
	valgrind $(VGFLAGS) ./$* $(ARGS)

# style50
style:
	style50 $(STYLE_FILES)

style-score:
	style50 -o score $(STYLE_FILES)

format:
	style50 -i $(BIN).c

# check50 / submit50
CHECK_FLAGS  ?=
SUBMIT_FLAGS ?=

check-local: CHECK_LOCAL := 1
check check-local:
	check50 $(if $(CHECK_LOCAL),--local,) $(CHECK_FLAGS) $(SLUG)

# CS50x 2026 pipeline: the final action is submit50
submit: all .WAIT style .WAIT check
	submit50 $(SUBMIT_FLAGS) $(SLUG)

# libcs50 man pages: make man GET=get_int  or  make get_int
define show_man
@test -f $(CS50_ROOT)/docs/$(1).3.gz || { echo "no man page: $(1)"; echo "available: $(notdir $(basename $(wildcard $(CS50_ROOT)/docs/*.3.gz)))"; exit 2; }
@man -l $(CS50_ROOT)/docs/$(1).3.gz
endef

man: FORCE
	$(call show_man,$(GET))

get_%: FORCE
	$(call show_man,$@)

# what libcs50 offers and where it is already used
cs50-functions:
	@for f in $$(grep -oE 'get_[a-z_]+' $(CS50_INC)/cs50.h | sort -u); do \
		used=$$(grep -l "$$f(" Week_*/*.c 2>/dev/null | tr '\n' ' '); \
		printf '%-13s %s\n' "$$f" "$${used:-(unused)}"; \
	done
	@printf '%-13s %s\n' string "$$(grep -l 'string ' Week_*/*.c 2>/dev/null | tr '\n' ' ')"

# introspection
define tool_paths
@$(foreach t,$(TOOLS),printf '%-12s %s\n' '$(t)' '$(or $(shell command -v $(t)),MISSING)';)
endef

env:
	@$(foreach v,$(ENV_VARS),printf '%-10s = %s\n' '$(v)' '$($(v))';)
	@echo
	$(tool_paths)

setup: $(CS50_LIB)
	@command -v $(CC) >/dev/null 2>&1 || { echo 'missing compiler: $(CC)'; exit 1; }
	$(tool_paths)
	@echo 'libcs50      $(CS50_LIB)'
	@echo
	@echo 'hint: pip install style50 check50 submit50'

print-%:
	@echo '$*=$($*)'

FORCE:

clean:
	rm -f $(BINS) $(SRCS:.c=.d)
	rm -rf $(DEPDIR)

help:
	@echo 'CS50C - CS50x 2026'
	@echo
	@echo 'usage: make <target> [PROG=...] [PROBLEM=...] [ARGS=...]'
	@echo '       make <verb> <thing>   e.g. make run hello, make submit mario/less'
	@echo
	@echo 'targets:'
	@echo '  all                     build every Week_*/*.c'
	@echo '  week1 / week2 ...       build one week'
	@echo '  rebuild                 clean, then build'
	@echo '  run hello [ARGS=...]    build and run one program'
	@echo '  debug hello             debug50 if installed, else gdb'
	@echo '  valgrind hello          memcheck one program'
	@echo '  Week_N/prog.run         run without the verb (also .debug/.valgrind)'
	@echo '  style [hello]           style50 diff (all sources by default)'
	@echo '  style-score [hello]     style50 score'
	@echo '  format hello            style50 -i (rewrites the file)'
	@echo '  check hello             check50 the CS50x 2026 slug'
	@echo '  check mario/less        nested problem slug'
	@echo '  check-local hello       check50 --local (offline)'
	@echo '  submit hello            build -> style50 -> check50 -> submit50'
	@echo '  libcs50                 rebuild ../libcs50'
	@echo '  man GET=get_int         open a libcs50 man page'
	@echo '  get_int                 short form of the above'
	@echo '  cs50-functions          libcs50 functions and where they are used'
	@echo '  env                     show variables and tool paths'
	@echo '  setup                   check tools and libcs50'
	@echo '  print-VAR               print a make variable, e.g. print-SLUG'
	@echo '  clean                   remove built programs, .d and .deps'
	@echo '  help                    this list'
	@echo
	@echo 'programs:'
	@$(foreach w,$(sort $(dir $(BINS))),printf '  %-9s %s\n' '$(w)' '$(notdir $(filter $(w)%,$(BINS)))';)
