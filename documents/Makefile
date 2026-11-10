SHELL = /bin/bash

SOURCE  ?= Trabajo-Teoria-1-Planificacion-PUD.tex
VERSION  = 2.1
NAME     = $(SOURCE:%.tex=%-v$(VERSION))


all:
	latexmk -pdf $(SOURCE) -jobname="$(NAME)" 
	cp $(NAME).pdf $(SOURCE:%.tex=%.pdf)

install-deps:
	sudo apt install \
		latexmk \
		texlive-latex-recommended \
		texlive-latex-extra

.PHONY: clean
clean:
	$(RM) -f $(NAME).pdf *.toc *.out *.aux *.log *.fls *.fdb_latexmk
