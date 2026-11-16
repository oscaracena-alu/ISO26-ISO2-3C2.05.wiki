SHELL = /bin/bash

all: generate-all-images

generate-all-images:
	plantuml -tpng -o ../img "**.puml"

compile-one:
	plantuml -tpng -o ../img "$(F)"

clean:
	$(RM) *.svg *.png
