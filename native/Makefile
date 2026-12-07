# libpcre2-8.a for `coil package --link-static pcre2-8=native/libpcre2-8.a`:
# PCRE2 built from its pinned release tarball as a static, position-
# independent library (8-bit code units only, no JIT: coil-regex calls
# neither pcre2_jit_compile nor the 16/32-bit API).
#
#   make            — native/libpcre2-8.a (and native/PCRE2-LICENCE.md)
#   make clean
#
# Needs curl, a C compiler and make; on Windows, MSYS2 MINGW64.

PCRE2_VERSION := 10.49
PCRE2_SHA256 := 53c156e1ba416a20da8e65395daa132da0d80e76910424caca3fcdae7831d384
PCRE2_TARBALL := pcre2-$(PCRE2_VERSION).tar.bz2
PCRE2_URL := https://github.com/PCRE2Project/pcre2/releases/download/pcre2-$(PCRE2_VERSION)/$(PCRE2_TARBALL)
SRC := build/pcre2-$(PCRE2_VERSION)

.PHONY: all static clean

all: static

static: libpcre2-8.a

build/$(PCRE2_TARBALL):
	mkdir -p build
	curl -fsSL -o $@.part $(PCRE2_URL)
	@got=$$( (sha256sum $@.part 2>/dev/null || shasum -a 256 $@.part) | awk '{print $$1}'); \
	if [ "$$got" != "$(PCRE2_SHA256)" ]; then \
		echo "$(PCRE2_TARBALL): sha256 $$got, expected $(PCRE2_SHA256)" >&2; rm -f $@.part; exit 1; \
	fi
	mv $@.part $@

$(SRC)/configure: build/$(PCRE2_TARBALL)
	tar -C build -xjf $<
	touch $@

libpcre2-8.a: $(SRC)/configure
	cd $(SRC) && ./configure --disable-shared --enable-static --with-pic --disable-jit
	$(MAKE) -C $(SRC) libpcre2-8.la
	cp -f $(SRC)/.libs/libpcre2-8.a $@
	cp -f $(SRC)/LICENCE.md PCRE2-LICENCE.md

clean:
	rm -rf ./build
	rm -f libpcre2-8.a PCRE2-LICENCE.md
