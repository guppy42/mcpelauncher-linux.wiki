### List all exports currently needed by mcpelauncher-linux

`grep -nR hybris_dlsym\(handle,\ \"_ . | awk -F '"' '{print $2}'`

betteR?
`grep -nR \"_Z |  awk -F '"' '{print $2}' > ../required_exports.txt`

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


# Example

Missing functions

* _ZN12StoreFactory11createStoreER13StoreListener
* _ZN21BlockTessallatorCache5resetER11BlockSourceRK8BlockPos
* _ZN21BlockTessallatorCache5resetER11BlockSourceRK8BlockPos

Last two lines are identical so we can ignore one


In this instance we should be able to replace 
'_ZN21BlockTessallatorCache5resetER11BlockSourceRK8BlockPos'
with
'_ZN21BlockTessellatorCache5resetER11BlockSourceRK8BlockPos'

in the source - finding the correct replacement can require a bit of luck but usually grepping for individual parts or the signature ( ER11BlockSourceRK8BlockPos ) can help narrow down the field.

(if you cant spot the difference they corrected a spelling mistake - BlockTess**a**llator -> BlockTess**e**llator )


_ZN12StoreFactory11createStoreER13StoreListener

was a bit more difficult -and I had to demangle it to figure out what was going on, seems they added an occulous store?


`StoreFactory::createStore(StoreListener&)`

->

`StoreFactory::createStores(StoreListenerMultistore&, OculusPlatformMessagePump*)`



_ZN12StoreFactory12createStoresER23StoreListenerMultistoreP25OculusPlatformMessagePump

Unforunately this was in a comment and not needed