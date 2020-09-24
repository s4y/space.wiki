To make a repo with a new space, *change into a new, empty directory* and paste the following into a shell (if prompted about pasting a string with tabs, just hit "OK"):

```
git init && git submodule add https://github.com/s4y/space && cat > Makefile <<'EOF' && cp -r space/static-default static
.PHONY: deps

run: deps
	git submodule update --init --remote
	cd space/server && go run ./main -static ../../static/

deps: \
	static/deps/three/build/three.module.js \
	static/deps/three/examples/jsm/loaders/GLTFLoader.js \
	static/deps/three/examples/jsm/utils/BufferGeometryUtils.js \

static/deps/three/%:
	mkdir -p "$(dir $@)"
	curl -Lo $@ "https://github.com/mrdoob/three.js/raw/master/$*"
EOF
```