FROM gcr.io/oss-fuzz-base/base-builder-python:v1@sha256:d36a290cf795794a3bb72c3f7c214a7a0068f9cefc9e93169ac6fa8a5066a8f3
RUN apt-get update && apt-get install -y make autoconf automake libtool
COPY . $SRC/cornucopia
WORKDIR cornucopia
COPY .clusterfuzzlite/build.sh $SRC/
