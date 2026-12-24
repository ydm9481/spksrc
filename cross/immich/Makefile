PKG_NAME = immich
PKG_VERS = 4.0.1
PKG_EXT = tar.gz
PKG_DIST_NAME = v$(PKG_VERS).$(PKG_EXT)
PKG_DIST_SITE = https://github.com/immich-app/immich/archive/refs/tags
PKG_DIST_FILE = $(PKG_NAME)-$(PKG_VERS).$(PKG_EXT)
PKG_DIR = $(PKG_NAME)-$(PKG_VERS)

# Immich v4 .nvmrc targets Node 26.15.1, but the Synology runtime is Node.js_v22
# and spksrc has no nodejs-24/26 native package. Build with Node 22 (pnpm 12
# supports Node 22; no engines.node floor above 22 found in v4.0.1) and let
# pnpm 12 (native binary) cannot be run by Node 22's Corepack (it looks for
# bin/pnpm.cjs), so install the pinned pnpm with npm instead. Runtime untested.
BUILD_DEPENDS = native/nodejs-22 native/extism-js native/binaryen native/nasm

DEPENDS = cross/libvips

# Node.js native dependencies (sharp, etc.) are only published for x64 and arm64
REQUIRE_64BIT = 1

HOMEPAGE = https://immich.app
COMMENT  = Self-hosted photo and video backup solution.
LICENSE  = AGPL-3.0

INSTALL_TARGET = immich_install
POST_INSTALL_TARGET = immich_post_install
ENV += PATH=$(WORK_DIR)/../../../native/nodejs-22/work-native/node/bin:$(WORK_DIR)/../../../native/extism-js/work-native/install/usr/local/bin:$(WORK_DIR)/../../../native/binaryen/work-native/install/usr/local/bin:$(WORK_DIR)/../../../native/nasm/work-native/install/usr/local/bin:$$PATH
ENV += COREPACK_ENABLE_AUTO_PIN=0
ENV += COREPACK_ENABLE_DOWNLOAD_PROMPT=0

include ../../mk/spksrc.cross-install.mk

# Map spksrc ARCH to Node.js arch for native module downloads
ifeq ($(findstring $(ARCH),$(ARMv8_ARCHS)),$(ARCH))
NODE_ARCH = arm64
else
NODE_ARCH = x64
endif

.PHONY: immich_install
immich_install:
	# Node 22 Corepack cannot run pnpm 12; install pinned pnpm via npm
	$(RUN) npm install -g pnpm@12.26.0

	# ------------------------------------------------------------
	# 1. Disable prepare scripts, save ML subproject
	# ------------------------------------------------------------
	$(RUN) bash -c 'if [ -d machine-learning ]; then cp -a machine-learning machine-learning-src; rm -rf machine-learning; fi'

	# ------------------------------------------------------------
	# 2. Install all deps (needed for building)
	# ------------------------------------------------------------
	$(RUN) pnpm install --frozen-lockfile --ignore-scripts
	# Ensure target-arch sharp prebuilt is available (frozen lockfile skips non-host platforms)
	$(RUN) pnpm add @img/sharp-linux-$(NODE_ARCH)@0.35.5 --filter immich --ignore-scripts 2>/dev/null || true

	# ------------------------------------------------------------
	# 3. Build (order: sdk -> plugin-sdk -> plugin-core -> cli -> server -> web)
	# ------------------------------------------------------------
	$(RUN) pnpm --filter @immich/sdk run build
	$(RUN) pnpm --filter @immich/plugin-sdk run build
	$(RUN) pnpm --filter @immich/plugin-core run build
	$(RUN) pnpm --filter @immich/cli run build
	# v4 server depends on @immich/native-core (Rust napi module, needs nasm)
	$(RUN) pnpm --filter @immich/native-core exec napi build --platform --release --esm --no-const-enum -o dist $(if $(RUST_TARGET),--target $(RUST_TARGET),)
	$(RUN) pnpm --filter immich run build
	$(RUN) pnpm --filter immich-web run build

	# ------------------------------------------------------------
	# 4. Deploy production-only copy using pnpm deploy
	# ------------------------------------------------------------
	$(RUN) rm -rf immich-deploy
	$(RUN) pnpm --filter immich deploy immich-deploy --frozen-lockfile --ignore-scripts
	# pnpm bookkeeping is not used at runtime and carries build timestamps
	$(RUN) rm -f immich-deploy/node_modules/.modules.yaml immich-deploy/node_modules/.pnpm-workspace-state-v1.json

	# @immich/native-core: the napi .node binding must sit next to dist/index.js
	# in the deployed copy, otherwise the microservices worker dies at startup
	# with "Cannot find native binding" (seen in 4.0.1-14). pnpm deploy does not
	# reliably carry it, so copy it explicitly and fail the build if absent.
	$(RUN) bash -c 'src=$$(ls native/crates/native_core_node/dist/*.node native/crates/native_core_node/*.node 2>/dev/null | head -1); \
		test -n "$$src" || { echo "ERROR: native-core .node was not built"; ls -la native/crates/native_core_node/dist/ 2>/dev/null; exit 1; }; \
		dst=$$(find immich-deploy/node_modules/.pnpm -path "*@immich/native-core/dist" -type d | head -1); \
		test -n "$$dst" || { echo "ERROR: @immich/native-core/dist not found in deploy output"; exit 1; }; \
		cp -a "$$src" "$$dst/"; echo "native-core binding: $$src -> $$dst/"; ls -la "$$dst"; \
		readelf -V "$$dst/$$(basename $$src)" 2>/dev/null | grep -o "GLIBC_[0-9.]*" | sort -Vu | tail -1 || true'

	# ------------------------------------------------------------
	# 5. Add web build to deploy dir
	# ------------------------------------------------------------
	$(RUN) cp -a web/build immich-deploy/web
	$(RUN) cp package.json immich-deploy/

	# ------------------------------------------------------------
	# 6. Remove non-runtime files from deploy
	# ------------------------------------------------------------
	# Remove dev-only packages shipped by pnpm deploy (immich monorepo
	# doesn't properly separate devDependencies)
	$(RUN) bash -c 'for pkg in \
		typescript eslint @eslint @typescript-eslint vitest jsdom \
		@swc @esbuild @rolldown; do \
		case $$pkg in \
			@*) dir="$${pkg#@}"; dir="$${dir%/*}/+$${dir#*/}"; \
				rm -rf immich-deploy/node_modules/$$pkg \
					immich-deploy/node_modules/.pnpm/$${dir}@* \
					immich-deploy/node_modules/.pnpm/*@*/node_modules/$$pkg 2>/dev/null ;; \
			*)  rm -rf immich-deploy/node_modules/$$pkg \
					immich-deploy/node_modules/.pnpm/$${pkg}@* \
					immich-deploy/node_modules/.pnpm/*@*/node_modules/$${pkg} 2>/dev/null ;; \
		esac; \
	done; \
	find immich-deploy/node_modules -type d \( -name __tests__ -o -name test -o -name tests -o -name example -o -name examples \) -exec rm -rf {} + 2>/dev/null || true'
	# Remove source maps, TypeScript sources, C sources, docs
	$(RUN) find immich-deploy/node_modules -type f \( \
		-name '*.ts' -o -name '*.map' -o -name '*.tsbuildinfo' -o \
		-name '*.c' -o -name '*.cpp' -o -name '*.cc' -o \
		-name '*.h' -o -name '*.hpp' -o \
		-name '*.gyp' -o -name '*.gypi' -o \
		-name 'README*' -o -name 'CHANGELOG*' -o -name 'HISTORY*' -o \
		-name 'AUTHORS*' -o -name 'CONTRIBUTORS*' -o \
		-name 'LICENSE*' -o -name 'COPYING*' \) -delete 2>/dev/null || true

	# Keep only target-arch native binaries
	$(RUN) bash -c 'if [ "$(NODE_ARCH)" = "x64" ]; then \
		find immich-deploy/node_modules -name "*.node" -path "*/linux/arm64/*" -delete; \
		find immich-deploy/node_modules -name "*.node" -path "*/linux-arm64*" -delete; \
	else \
		find immich-deploy/node_modules -name "*.node" -path "*/linux/x64/*" -delete; \
		find immich-deploy/node_modules -name "*.node" -path "*/linux-x64*" -delete; \
	fi'

	# Remove musl variants
	$(RUN) find immich-deploy/node_modules -type d -name "*musl*" -exec rm -rf {} + 2>/dev/null || true

	# ------------------------------------------------------------
	# 7. Patch hardcoded PostgreSQL binary paths
	# ------------------------------------------------------------
	# Immich assumes Linux paths like /usr/lib/postgresql/*/bin/pg_dump
	# DSM has these at /usr/local/bin/ via SPK_COMMANDS symlinks
	$(RUN) sed -i 's|/usr/lib/postgresql/[^/]*/bin/|/usr/local/bin/|g' \
		immich-deploy/dist/services/database-backup.service.js 2>/dev/null || true

	# ------------------------------------------------------------
	# 8. Install to staging
	# ------------------------------------------------------------
	install -m 755 -d $(STAGING_INSTALL_PREFIX)/share/immich
	cp -a $(WORK_DIR)/$(PKG_DIR)/immich-deploy/* $(STAGING_INSTALL_PREFIX)/share/immich/
	# Server expects web files at $IMMICH_BUILD_DATA/www/
	@if [ -d $(STAGING_INSTALL_PREFIX)/share/immich/web ]; then \
		mv $(STAGING_INSTALL_PREFIX)/share/immich/web $(STAGING_INSTALL_PREFIX)/share/immich/www; \
	fi
	# Create build-lock.json so server doesn't warn at startup
	printf '{"build":"%s"}\n' "$$(date -u +%Y%m%dT%H%M%S)" > $(STAGING_INSTALL_PREFIX)/share/immich/build-lock.json
	# Install ML Python source (bundled with the main app, used by optional ML worker)
	install -m 755 -d $(STAGING_INSTALL_PREFIX)/share/immich/immich-ml
	cp -a $(WORK_DIR)/$(PKG_DIR)/machine-learning-src/immich_ml $(STAGING_INSTALL_PREFIX)/share/immich/immich-ml/
	# Install plugin-core (built-in workflow plugin)
	install -m 755 -d $(STAGING_INSTALL_PREFIX)/share/immich/plugins/immich-plugin-core/dist
	cp -a $(WORK_DIR)/$(PKG_DIR)/packages/plugin-core/dist/* $(STAGING_INSTALL_PREFIX)/share/immich/plugins/immich-plugin-core/dist/
	cp -a $(WORK_DIR)/$(PKG_DIR)/packages/plugin-core/manifest.json $(STAGING_INSTALL_PREFIX)/share/immich/plugins/immich-plugin-core/

	# ------------------------------------------------------------
	# 9. Generate PLIST
	# ------------------------------------------------------------
	( cd $(STAGING_INSTALL_PREFIX) && \
		find share/immich -type f -o -type l | sort ) \
		> $(WORK_DIR)/$(PKG_NAME).plist

.PHONY: immich_post_install
# sharp >= 0.35 names the binary sharp-linux-<arch>-<version>.node
immich_post_install:
	@$(MSG) "Redirect sharp RPATH to target/lib for HEIC-enabled libvips"
	SHARP_NODE=$$(find $(STAGING_INSTALL_PREFIX)/share/immich/node_modules -name "sharp-linux-$(NODE_ARCH)*.node" 2>/dev/null | head -1); \
	if [ -n "$$SHARP_NODE" ]; then \
	  patchelf --set-rpath /var/packages/immich/target/lib "$$SHARP_NODE"; \
	else \
	  $(MSG) "Warning: sharp-linux-$(NODE_ARCH).node not found, skipping RPATH fix" >&2; \
	fi
	@$(MSG) "Removing wrong-arch native binaries (keep all target-arch bindings)"
	# v4 ships several napi bindings (@immich/native-core, @immich/walkrs,
	# bcrypt, ...). The old blanket cleanup deleted every .node except
	# sharp/native-core/bcrypt, which stripped walkrs and killed startup
	# with "Cannot find native binding" (seen in 4.0.1-16). Only remove
	# bindings for other platforms/architectures now.
	bash -c 'if [ "$(NODE_ARCH)" = "x64" ]; then other=arm64; else other=x64; fi; \
		find $(STAGING_INSTALL_PREFIX)/share/immich/node_modules -name "*.node" \( \
			-name "*linux-$$other*" -o -path "*/linux/$$other/*" \
			-o -name "*darwin*" -o -name "*win32*" -o -name "*musl*" \
			-o -name "*freebsd*" \) -delete 2>/dev/null || true'
	@for pat in '*native-core*.node' '*walkrs*.node' '*bcrypt*.node'; do \
		test -n "$$(find $(STAGING_INSTALL_PREFIX)/share/immich/node_modules -name "$$pat" -print -quit)" || { echo "ERROR: $$pat missing from staging after cleanup" >&2; exit 1; }; \
	done
	@$(MSG) "Native bindings shipped:"
	@find $(STAGING_INSTALL_PREFIX)/share/immich/node_modules -name '*.node' | sort
	@$(MSG) "Point native-core RPATH at bundled libvips and verify symbols"
	# @immich/native-core links libvips >= 8.19 (vips_unlimited_set,
	# vips_image_get_gainmap); with libvips 8.18 the loader dies at startup
	# with "undefined symbol: vips_unlimited_set" (seen in 4.0.1-15).
	NC_NODE=$$(find $(STAGING_INSTALL_PREFIX)/share/immich/node_modules -name '*native-core*.node' -print -quit); \
	patchelf --set-rpath /var/packages/immich/target/lib "$$NC_NODE"; \
	readelf -d "$$NC_NODE" | grep -E 'NEEDED|RPATH|RUNPATH' || true; \
	nm -D --defined-only $(STAGING_INSTALL_PREFIX)/lib/libvips.so.42 | grep -q ' vips_unlimited_set$$' || { echo "ERROR: bundled libvips lacks vips_unlimited_set (need >= 8.19)" >&2; exit 1; }; \
	nm -D --defined-only $(STAGING_INSTALL_PREFIX)/lib/libvips.so.42 | grep -q ' vips_image_get_gainmap$$' || { echo "ERROR: bundled libvips lacks vips_image_get_gainmap (need >= 8.19)" >&2; exit 1; }
	@$(MSG) "Removing dev-only packages from node_modules"
	bash -c 'for pkg in typescript eslint @typescript-eslint @swc @esbuild @rolldown vitest jsdom; do \
		case $$pkg in @*) d=".pnpm/$${pkg#@}"; d="$${d/\//+}@*"; rm -rf $(STAGING_INSTALL_PREFIX)/share/immich/node_modules/$${pkg} $(STAGING_INSTALL_PREFIX)/share/immich/node_modules/$${d} 2>/dev/null ;; \
		*) rm -rf $(STAGING_INSTALL_PREFIX)/share/immich/node_modules/$${pkg} $(STAGING_INSTALL_PREFIX)/share/immich/node_modules/.pnpm/$${pkg}@* 2>/dev/null ;; \
		esac; \
	done'
