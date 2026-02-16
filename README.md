 (cd "$(git rev-parse --show-toplevel)" && git apply --3way <<'EOF' 
diff --git a/README.md b/README.md
new file mode 100644
index 0000000000000000000000000000000000000000..842f5858cdf0e400f28f6aa075f338be8bffdc97
--- /dev/null
+++ b/README.md
@@ -0,0 +1,67 @@
+# Monitor educativo de procesos (Windows/Linux)
+
+Proyecto de ejemplo para **inventario + telemetría** de procesos con enfoque defensivo:
+
+- Enumera procesos en ejecución con `psutil`.
+- Guarda metadatos y métricas en SQLite.
+- Permite consultas básicas de análisis (`top-memory`, `new-executables`).
+
+> ⚠️ Alcance ético: esta herramienta **no** implementa inyección, lectura/escritura de memoria remota, hooks ni manipulación de juegos.
+
+## Requisitos
+
+- Python 3.10+
+- `psutil`
+
+```bash
+pip install psutil
+```
+
+## Uso rápido
+
+Inicializar DB:
+
+```bash
+python process_monitor.py --db data/monitor.db init-db
+```
+
+Capturar snapshot:
+
+```bash
+python process_monitor.py --db data/monitor.db snapshot
+```
+
+Capturar incluyendo command line (dato sensible):
+
+```bash
+python process_monitor.py --db data/monitor.db snapshot --include-cmdline
+```
+
+Top memoria últimos 10 min:
+
+```bash
+python process_monitor.py --db data/monitor.db top-memory --minutes 10 --limit 20
+```
+
+Ejecutables nuevos últimas 24h:
+
+```bash
+python process_monitor.py --db data/monitor.db new-executables --hours 24
+```
+
+## Esquema
+
+Se implementan tablas:
+
+- `host`
+- `executable`
+- `process_instance` (clave lógica: `host + pid + start_time_utc`)
+- `process_sample`
+
+Con índices para consultas por proceso/tiempo y hash.
+
+## Pruebas
+
+```bash
+python -m pytest -q
+```
 
EOF
)
