# Fuzz build only. Nothing here ships in the plugin, and the engine stays standard library.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:ddef36ee22c7f36b3e0782a4c336cd863d9f13a276c0c2dc57e42dc06e2e842b
COPY . $SRC/ant-vc
WORKDIR $SRC/ant-vc
COPY .clusterfuzzlite/build.sh $SRC/
