SHELL = /bin/bash

SOURCE ?= Trabajo-Teoria-1-Planificacion-PUD.tex


all:
	latexmk -pdf $(SOURCE)

install-deps:
	sudo apt install \
		latexmk \
		texlive-latex-recommended \
		texlive-latex-extra

.PHONY: clean
clean:
	$(RM) -f $(SOURCE:%.tex=%.pdf) *.aux *.log *.fls *.fdb_latexmk
