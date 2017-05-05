### List all exports currently needed by mcpelauncher-linux

`grep -nR hybris_dlsym\(handle,\ \"_ . | awk -F '"' '{print $2}'`

( run command in the mcpelauncher-linux source directory )

### List all exports provided by current version of minecraftpe.so

`nm -D libminecraftpe.so | awk '{print $3}'`

now pipe the contents of each to a file and run
`comm <(sort required_exports.txt) <(sort exports.txt) -23`

assuing you piped the list of needed exports to 'required_exports.txt' and the list of provided exports to 'exports.txt' ofcourse.


armed with this list you can try and find the replacement functionality ( usually the function is simply renamed or has a new signature )

**Hint**

if it helps you can de-mangle the name with the command `c++filt`

like so;

`comm <(sort required_exports.txt) <(sort exports.txt) -23 | c++filt`

`c++filt < exports.txt`


