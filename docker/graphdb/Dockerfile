# ==== GRAPHDB IMAGE: start ====
FROM ontotext/graphdb:11.5.3

# Heap size; override at build time with --build-arg GDB_HEAP_SIZE=4g
ARG GDB_HEAP_SIZE=2g
ENV GDB_HEAP_SIZE=${GDB_HEAP_SIZE}

EXPOSE 7200

# Data, logs and repo configs live here; mounted as a volume in compose
VOLUME ["/opt/graphdb/home"]

HEALTHCHECK --interval=15s --timeout=5s --start-period=30s --retries=5 \
  CMD curl -fs http://localhost:7200/rest/repositories || exit 1
# ==== GRAPHDB IMAGE: end ====
