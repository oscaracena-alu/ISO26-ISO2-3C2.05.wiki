SHELL = /bin/bash

all:

generate-images:
	plantuml -tsvg "**.puml"
	plantuml -tpng "**.puml"

clean:
	$(RM) *.svg *.png
