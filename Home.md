Building the analyzer:

    mkdir goblint
    cd goblint
    git clone git@github.com:goblint/analyzer.git
    git clone http://www.pps.jussieu.fr/~kerneis/software/repos/cil.git
    cd cil
    git clone http://www.pps.jussieu.fr/~kerneis/software/repos/ocamlutil.git
    ./configure
    make
    cd ../analyzer
    ./configure
    make