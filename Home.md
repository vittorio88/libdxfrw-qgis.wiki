
How to merge library in arbitrary path from one repository to it's upstream  

Note: libdxfrw's path has been swapped in the qgis repository several times. 
Since the library has swapped paths so many times, the repositories need
to be stitches together in order to have readable git diffs. The stitching is 
performed in 4 different parts


# clone repos
    mkdir ~/dev/cpp && cd ~/dev/cpp  
    git clone https://github.com/jef-n/QGIS.git QGIS_jef-n  
    git clone https://github.com/qgis/QGIS.git QGIS_qgis  
    git clone git://git.code.sf.net/p/libdxfrw/code libdxfrw-code  

## START PART 1
### extract dwg-import with libdxfrw location 1
    cd QGIS_jef-n  
    git checkout master  
    git branch -D dwg-import-pt1 # delete if already exists  
    git branch    dwg-import-pt1 origin/dwg-import  
    git checkout  dwg-import-pt1  

### Extract commits with libdxfrw location 1
    git filter-branch --force --prune-empty --subdirectory-filter src/libdxfrw  @  

### Remove last commit that references newer position of libdxfrw
    git reset --hard HEAD~1  

### Place all contents in subdirectory src (ignore errors on mving src/ dir)
    git filter-branch --force --tree-filter \  
        'mkdir src/; mv * src/ || true' @  

### add libdxfrw as upstream
    git remote add upstream ../libdxfrw-code/  
    git fetch  

### checkout first filtered jef-n/QGIS commit 
    first_commit=$(git log --oneline | tail -n1 | awk '{print $1}')  
    git checkout $first_commit  

### rebase this commit for last sourceforge commit
    git rebase upstream/master  

### fix conflict and commit
    git checkout --theirs src/libdxfrw.h  
    git add src/libdxfrw.h  
    git rebase --continue  

### repositories are now linked. check with:  
    git log  

### rebase filtered next jef-n/QGIS commit
    git rebase upstream/master dwg-import-pt1  

## START PART 2

### Create part 2 branch
    git branch dwg-import-pt2 origin/dwg-import  
    git checkout dwg-import-pt2  

### Extract commits that include a specific path
    git filter-branch --force --prune-empty --subdirectory-filter src/app/dwg/libdxfrw  @  

### Rename libdxfrw directory to src
    git filter-branch --force --tree-filter \  
        'mkdir src/; mv * src/ || true' @  

### checkout first filtered jef-n/QGIS commit 
    first_commit=$(git log --oneline | tail -n1 | awk '{print $1}')  
    git checkout $first_commit  

### rebase this commit for last sourceforge commit
    git rebase dwg-import-pt1  

### fix conflicts
    git checkout --theirs src/drw_classes.h  
    git checkout --theirs src/drw_entities.h  
    git checkout --theirs src/drw_header.h   
    git checkout --theirs src/drw_objects.h  
    
    git add src/drw_classes.h  
    git add src/drw_entities.h  
    git add src/drw_header.h  
    git add src/drw_objects.h  


### continue rebase
    git rebase --continue  
    git rebase dwg-import-pt1 dwg-import-pt2  


## Start Part 3

### Go to QGIS master 
    cd ../QGIS_qgis  
    git checkout master  
    git branch dwg-import-pt3  
    git checkout dwg-import-pt3  

### get upstream
    git remote add upstream ../QGIS_jef-n  
    git fetch  

### Extract commits that include a specific path
    git filter-branch --force --prune-empty --subdirectory-filter src/app/dwg/libdxfrw  @  

### Place all contents in subdirectory src (ignore errors on mving src/ dir)
    git filter-branch --force --tree-filter \  
        'mkdir src/; mv * src/ || true' @  

### Rebase onto jef-n last commit
    git rebase upstream/dwg-import-pt2  

    git checkout --theirs src/CMakeLists.txt  
    git checkout --theirs src/drw_entities.cpp  
    git checkout --theirs src/intern/dwgbuffer.cpp  
    git checkout --theirs src/intern/dwgreader.cpp  
    git checkout --theirs src/intern/dwgreader15.cpp  
    git checkout --theirs src/intern/dwgutil.cpp  
    git checkout --theirs src/intern/rscodec.cpp  
    
    git add src/CMakeLists.txt  
    git add src/drw_entities.cpp  
    git add src/intern/dwgbuffer.cpp  
    git add src/intern/dwgreader.cpp  
    git add src/intern/dwgreader15.cpp  
    git add src/intern/dwgutil.cpp  
    git add src/intern/rscodec.cpp  

### finish rebase and rewrite branch
    git rebase --continue  
    git branch dwg-import-pt3  

## Start Part 4
    git checkout master  
    git branch dwg-import-pt4  
    git checkout dwg-import-pt4  

### Extract commits that include a specific path
    git filter-branch --force --prune-empty --subdirectory-filter external/libdxfrw  @  

### Place all contents in subdirectory src (ignore errors on mving src/ dir)
    git filter-branch --force --tree-filter \  
        'mkdir src/; mv * src/ || true' @  

### rebase first commit of filtered branch for dwg-import-pt3
    first_commit=$(git log --oneline | tail -n1 | awk '{print $1}')  
    git checkout $first_commit  
    git rebase dwg-import-pt3  

### get "their" copy
    git checkout --theirs src/*  
    git add src/*  
    git rebase --continue  

### rebase rest of branch
    git rebase HEAD dwg-import-pt4  

