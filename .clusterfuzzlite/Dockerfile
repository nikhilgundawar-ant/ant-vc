# Fuzz build only. Nothing here ships in the plugin, and the engine stays standard library.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:0a8320abad554f96ef9101c8bb4d084c64ce65102309a873567ce19a4bc2675f
COPY . $SRC/ant-vc
WORKDIR $SRC/ant-vc
COPY .clusterfuzzlite/build.sh $SRC/
