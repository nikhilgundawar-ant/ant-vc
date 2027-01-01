# Fuzz build only. Nothing here ships in the plugin, and the engine stays standard library.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:3644bf12da09a918fcbb3aacfc55e137300169cac657a1e33be3008fa4787ccc
COPY . $SRC/ant-vc
WORKDIR $SRC/ant-vc
COPY .clusterfuzzlite/build.sh $SRC/
