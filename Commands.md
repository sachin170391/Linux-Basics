pwd               #present working directory
ls                #list files only
ls -l             #list files with long format (size, permisssion and all)
ls -la            #list hideen files as well.
ls -lt            #list files sorted by time newly created file first
ls -ltr           #list oldest file first
ll                # alias for ls -l
cd                # change directory to the users home 
cd ~              # same as cd
cd -              # take you to previous directory 
cd ../..          # take you 2 level up
cd /                                                             # take you to the root users directory 
mkdir test                                                       # create directory no subdirectory
mkdir test,test1                                                 # create multiple directories no subdirectory
mkdir -p raw/test                                                # create parent directory without fail
mkdir -p terraform/{dev,stage,prod}                              # create multiple folder in parent directory
mkdir -v test                                                    # verbose what is being created
rm -rf /var/log/old_logs                                         # removing files and folders recursively without prompt
cp -r source destination                                         # copy recursively files and folders
cp -f file.txt /tmp/                                             # copy file with overwrite
cp -rf source destination                                        # copy recursively files and folders with overwrite
cp -a source destination                                         # copy everything includin same file permission and other attributes
mv file1.txt file2.txt /backup/                                  # move file1.txt and file2.txt to backup folder
touch hello.txt                                                  # create empty hello file.
tree -L 2                                                        # directory structure level 2

