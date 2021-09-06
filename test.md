harbor doesn't support oci image under version 2.0
add format to push your image to harbor
podman build --rm -t cr.yms.samsungds.net/garage/redis-test --format docker --build-arg PIP_ARGS="${PIP_ARGS}" .
