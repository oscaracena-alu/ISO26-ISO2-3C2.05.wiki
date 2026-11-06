SHELL = /bin/bash

all: generate-all-images

generate-all-images:
	plantuml -tsvg "**.puml"
	plantuml -tpng "**.puml"

compile-one:
	plantuml -tpng "$(F)"

clean:
	$(RM) *.svg *.png
