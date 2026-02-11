SOURCE = "spencer-christensen_resume.tex"
OPEN_TARGET = "spencer-christensen_resume.pdf"

CLEAN_PATTERNS = *.aux *.log *.out *.fls *.fdb_latexmk *.xdv

default: build clean open

build:
	latexmk -xelatex ${SOURCE}

clean:
	rm -f ${CLEAN_PATTERNS}

open:
	open ${OPEN_TARGET}

