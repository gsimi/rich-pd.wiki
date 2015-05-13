* Download and install git http://git-scm.com/downloads
* Setup git https://help.github.com/articles/set-up-git/


    # remote connection
    ssh -Y lhcb-wn-01.pn.pd.infn.it

    # setup root
    . /cvmfs/lhcb.cern.ch/group_login.sh 
    . /cvmfs/lhcb.cern.ch/lib/RootConfig/5.34.18/x86_64-slc6-gcc48-opt/bin/thisroot.sh
    
    # download from the repository using svn
    #  [with git instead do: git clone git@github.com:gsimi/rich-pd.git]
     svn co --depth empty https://github.com/gsimi/rich-pd
     cd rich-pd/
     svn update trunk
     cd trunk/
    
    # setup the location of the data
     cd rich-pd/trunk/pmt-test-facility/workdir/
     ln -s /lhcbdata/rich/data/dataset2/ data
     root -l
    
    # compile and run a fit
    root [0] .L analysis/pmtfitf.cc+
    root [1] .L analysis/fitscan.cc+
    root [2] TF1 *f=fitscan("data/px32/950V/ph.root",0,1,false,5)
    root [3] TF1 *f=fitscan("data/px32/950V/ph.root",0,1,false,3)
    root [4] drawcontributions_gaus(f)
    root [5] TF1 *f=fitscan("data/px32/950V/ph.root",0,1,false,6)

    # to fit a list of files
    ls data/px*/950V/ph.root>filelist.txt
    root -l
    root [0] .L analysis/pmtfitf.cc+
    root [1] .L analysis/fitscan.cc+
    root [2] mfitscan()
    root [3] TTree *t=getTree()

