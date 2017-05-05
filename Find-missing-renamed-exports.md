This page is a bit of a mess currently as I am still finding figuring this out, I'll update it as I learn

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

New missing list for 1.1.0.9:

* _ZN12StoreFactory11createStoreER13StoreListener
* _ZN19AppPlatform_android11getDeviceIdEv
* _ZN21BlockTessallatorCache5resetER11BlockSourceRK8BlockPos
* _ZN4FMOD12ChannelGroup8addGroupEPS0_bPPNS_13DSPConnectionE
* _ZN4FMOD14ChannelControl11getDSPClockEPyS1_
* _ZN4FMOD14ChannelControl12addFadePointEyf
* _ZN4FMOD14ChannelControl15set3DAttributesEPK11FMOD_VECTORS3_S3_
* _ZN4FMOD14ChannelControl4stopEv
* _ZN4FMOD14ChannelControl7setMuteEb
* _ZN4FMOD14ChannelControl8setDelayEyyb
* _ZN4FMOD14ChannelControl8setPitchEf
* _ZN4FMOD14ChannelControl9isPlayingEPb
* _ZN4FMOD14ChannelControl9setPausedEb
* _ZN4FMOD14ChannelControl9setVolumeEf
* _ZN4FMOD5Sound11getSubSoundEiPPS0_
* _ZN4FMOD5Sound15getNumSubSoundsEPi
* _ZN4FMOD5Sound19set3DMinMaxDistanceEff
* _ZN4FMOD5Sound7releaseEv
* _ZN4FMOD5Sound7setModeEj
* _ZN4FMOD5Sound9getFormatEP15FMOD_SOUND_TYPEP17FMOD_SOUND_FORMATPiS5_
* _ZN4FMOD6System10getVersionEPj
* _ZN4FMOD6System11createSoundEPKcjP22FMOD_CREATESOUNDEXINFOPPNS_5SoundE
* _ZN4FMOD6System11mixerResumeEv
* _ZN4FMOD6System12createStreamEPKcjP22FMOD_CREATESOUNDEXINFOPPNS_5SoundE
* _ZN4FMOD6System12mixerSuspendEv
* _ZN4FMOD6System13getDriverInfoEiPciP9FMOD_GUIDPiP16FMOD_SPEAKERMODES4_
* _ZN4FMOD6System13getNumDriversEPi
* _ZN4FMOD6System13set3DSettingsEfff
* _ZN4FMOD6System17getSoftwareFormatEPiP16FMOD_SPEAKERMODES1_
* _ZN4FMOD6System18createChannelGroupEPKcPPNS_12ChannelGroupE
* _ZN4FMOD6System21getMasterChannelGroupEPPNS_12ChannelGroupE
* _ZN4FMOD6System23set3DListenerAttributesEiPK11FMOD_VECTORS3_S3_S3_
* _ZN4FMOD6System4initEijPv
* _ZN4FMOD6System5closeEv
* _ZN4FMOD6System6updateEv
* _ZN4FMOD6System7releaseEv
* _ZN4FMOD6System9playSoundEPNS_5SoundEPNS_12ChannelGroupEbPPNS_7ChannelE
* _ZN4FMOD6System9setDriverEi
* _ZN4FMOD6System9setOutputE15FMOD_OUTPUTTYPE
* _ZNK11AppPlatform14useCenteredGUIEv