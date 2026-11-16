SHELL = /bin/bash


all: generate-all-images

generate-all-images:
	plantuml -tpng -o ../img "**.puml"

compile-one:
	plantuml -tpng -o ../img "$(F)"

compile-missing:
	@missing=""; \
	for f in *.puml; do \
		[ -e "$$f" ] || continue; \
		target=$$(awk '/^@(startuml|startsalt)/ { if ($$2 != "") print $$2; exit }' "$$f"); \
		if [ -z "$$target" ]; then \
			target="$${f%.puml}"; \
		fi; \
		if [ ! -f "../img/$$target.png" ]; then \
			missing="$$missing $$f"; \
		fi; \
	done; \
	if [ -n "$$missing" ]; then \
		echo "Compilando diagramas faltantes:$$missing"; \
		plantuml -tpng -o ../img $$missing; \
	else \
		echo "No faltan imagenes en ../img. Todos los diagramas estan generados."; \
	fi

clean:
	$(RM) *.svg *.png
