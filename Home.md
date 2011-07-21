Building the analyzer:

    mkdir goblint && cd goblint
    git clone git@github.com:goblint/analyzer.git
    git clone -b master http://www.pps.jussieu.fr/~kerneis/software/repos/cil.git
    cd cil
    git clone -b master http://www.pps.jussieu.fr/~kerneis/software/repos/ocamlutil.git
    ./configure && make
    cd ../analyzer
    ./configure && make

If you also need to analyze Kernel code, continue as follows:

    cd ..
    git clone git@github.com:goblint/bench.git

    